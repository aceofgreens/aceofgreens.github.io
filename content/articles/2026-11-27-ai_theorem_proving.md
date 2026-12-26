---
Title: Formal Mathematics, Lean, and AI Theorem Proving
Date: 2026-11-27 18:00:00 +0000
Tags: ai, rl, cs
Slug: ai_theorem_proving
---

For two and a half millennia, mathematical truth has been a social contract: you write an argument in prose and symbols, peers read it, and if no one spots a crack, the theorem enters the canon. Today, a genuinely different way of establishing certainty has moved from niche curiosity to center stage. And that is writing proofs as computer programs checked by proof assistants, with AI models doing much of the construction. We are seeing the end of the romantic era of mathematics, the age of heroes, with mythological figures like Andrew Wiles and Grigori Perelman. Instead, welcome to the large-scale, heavy-duty industrial era of mathematics.

The turning point arrived in late 2026, when AI-assisted Lean projects produced machine-checked results across some of the hardest open problems in mathematics and theoretical computer science:

- [Navier–Stokes](https://en.wikipedia.org/wiki/Navier%E2%80%93Stokes_equations): certain forced 3D fluid flows can blow up in finite time.
- [Yang–Mills](https://en.wikipedia.org/wiki/Yang%E2%80%93Mills_existence_and_mass_gap): 4D quantum Yang–Mills theory exists mathematically.
- [Exponential Time Hypothesis](https://en.wikipedia.org/wiki/Exponential_time_hypothesis): subexponential, though not polynomial, algorithms for 3-SAT.
- [Algebraic P vs. NP](https://en.wikipedia.org/wiki/VP_vs._VNP_problem): certain polynomials cannot be computed by small arithmetic circuits.
- [Riemann Hypothesis](https://en.wikipedia.org/wiki/Riemann_hypothesis): deep prime number properties.
- [Lattice cryptography](https://en.wikipedia.org/wiki/Lattice-based_cryptography): a theoretical quantum algorithm solving structured lattice problems faster than expected, though far too slow to break real-world encryption.
- [Fourier transform](https://en.wikipedia.org/wiki/Fast_Fourier_transform): improved theoretical bounds from $n \log n$ to $n \sqrt{\log n}$.
- [Matrix multiplication](https://en.wikipedia.org/wiki/Matrix_multiplication_algorithm): lower bound of $n^{9/4}$ operations for multiplying $n \times n$ matrices.
- [3SUM](https://en.wikipedia.org/wiki/3SUM): breaking the classic $n^2$ barrier for finding three numbers that sum to zero.


How does a computer check a mathematical proof? And how did neural networks become capable of building million-line formal proofs? Let's build the whole stack from first principles: formal logic as programming, the internals of the Lean 4 compiler, how AI provers train and search inside it, and where mechanical verification ends.

### Proofs as Programs

What is a mathematical proof? At bottom, it is a finite chain of tiny, purely syntactic rules taking axioms and hypotheses to a conclusion. Finding that chain can take centuries of insight; checking that every step obeys a legal rule is completely mechanical. Proof assistants turn this asymmetry into software through the [Curry–Howard correspondence](https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence), which describes proofs-as-programs, i.e. a direct relationship between mathematical proofs and typed programs.

Start with an ordinary typed language. A function signature `f : Int → Bool` is a contract: give me an `Int`, and I guarantee I can build you a `Bool`. To satisfy the contract, you must write code that constructs a `Bool`, and the compiler verifies it. So far, the connection between types and sets of mathematical objects should be evident.

Now make one upgrade: allow **dependent types**, where a *type* is allowed to mention *values* (such as a variable `n : ℕ`). Consider a type definition like `type BoundedInt(n) = {i:Int | i<=n}`. Here the type `BoundedInt(5)` is different from `BoundedInt(6)`, because `BoundedInt` depends on `n`. In Lean, we use dependent types to write mathematical statements as types - for example, `IsEven (n * n) : Prop`. Let's digest this. In Lean's syntax, function application uses a space (`IsEven ...`), parentheses simply group `n * n` into one argument, the colon `:` means "has type", and `Prop` is Lean's built-in type of logical propositions (statements that can be proved). So `IsEven (n * n) : Prop` says that applying `IsEven` to `n * n` produces a mathematical proposition - a type representing the claim `"n * n is even"`. So, to summarize: `IsEven (n * n)` is a dependent type. `IsEven (n * n) : Prop` classifies that type as a logical proposition. And finally, a value (term) of type `IsEven (n * n)` is a proof of that proposition. What follows is:

- **Proof = Program.** A proof of $P$ is literally a value (term) `p` whose type is `P`.
- **Implication ($P \implies Q$) = Function (`P → Q`).** Proving "$P$ implies $Q$" means writing a function that transforms any proof of `P` into a proof of `Q`.
- **Universal quantifier ($\forall n,\, P(n)$) = Dependent function.** Proving a claim for all `n : ℕ` means writing a function that takes any `n` and returns a value (=proof) of dependent type `P n`.
- **Existential quantifier ($\exists k,\, P(k)$) = Pair.** Proving "there exists a $k$" means returning a tuple `⟨k, hk⟩`: the concrete witness `k` bundled with a variable (=proof) `hk` of dependent type `P k`.
- **Negation ($\neg P$) = Function to the empty type (`P → False`).** To understand why, consider that, philosophically, what is true is that which exists. We cannot create impossible things. Therefore the type of impossible things, in Lean called `False`, has *zero constructors*. It is impossible to create a value of type `False`. Proving "not $P$" therefore means writing a function that, if someone ever handed you a proof of `P`, would produce the impossible.

It can only be that either no value of type `P` exists, or that no function of signature `P → False` exists. If Lean's compiler verifies that `f : P → False` compiles, you know the function isn't broken. That leaves only the first option: no value of type `P` can ever exist, so $P$ must be false. And if someone managed to compile both a `p : P` and an `f : P → False`, then `f p` would produce a value of type `False`, which would mean Lean's own kernel has a fatal soundness bug!


### Programs and Tactics


Let's prove that if $n$ is even, then $n^2$ is even. First, we define what "even" means as a proposition: an existential statement saying there is some $k$ with $n = 2k$:

```lean
import Mathlib.Tactic

def IsEven (n : ℕ) : Prop := ∃ k : ℕ, n = 2 * k
```

Next, we translate the theorem into a function signature using our Curry–Howard rules:

- `(n : ℕ)` stands for "for all natural numbers $n$" (a universal quantifier is an input parameter).
- `(h : IsEven n)` assumes $n$ is even (an implication takes a proof as input; by convention, hypothesis names start with `h`).
- `: IsEven (n * n)` is the return type: a proof that $n^2$ is even.

Now let's try to **write the proof directly as a program** (called *term mode*). Since `h` has type `∃ k, n = 2 * k`, it is a pair, so we unpack it with `let ⟨k, hk⟩ := h` to get the witness `k` and its proof `hk : n = 2 * k`. To return an `IsEven (n * n)`, we must build a new pair `⟨witness, proof⟩`. Notice that $n \cdot n = (2k) \cdot n = 2 \cdot (kn)$, so `k * n` works as our witness, and we just need a proof value of type `n * n = 2 * (k * n)`:

```lean
-- Direct proof program (term mode)
theorem even_sq_term (n : ℕ) (h : IsEven n) : IsEven (n * n) :=
  let ⟨k, hk⟩ := h
  ⟨k * n, (congrArg (· * n) hk).trans (Nat.mul_assoc 2 k n)⟩
```

The last line is where all the action is:

1. `congrArg` ("congruence of argument") encodes the basic rule *"if $a = b$, then $f(a) = f(b)$."* It takes two inputs: a function `f` and a proof of `a = b`. Here `(· * n)` is Lean's shorthand for the anonymous function `fun x => x * n` (the dot `·` stands for the input `x`), and `hk` is our proof of `n = 2 * k`. Applying `congrArg` to these two inputs returns a proof `p1` of type `n * n = (2 * k) * n`.
2. `Nat.mul_assoc` is a library theorem (a dependent function) taking three natural numbers `a b c` and returning a proof of `(a * b) * c = a * (b * c)`. Passing the inputs `2`, `k`, and `n` returns a proof `p2` of type `(2 * k) * n = 2 * (k * n)`.
3. `Eq.trans` encodes transitivity of equality: given two inputs - a proof of `A = B` and a proof of `B = C` - it returns a proof of `A = C`. Writing `p1.trans p2` is just dot notation for `Eq.trans p1 p2`. Because `p1`'s right-hand side `(2 * k) * n` matches `p2`'s left-hand side, chaining them produces a proof of type `n * n = 2 * (k * n)` - the exact second element needed for our pair `⟨k * n, ...⟩`.

That's what a theorem looks like. However, mathematicians don't prove problems bottom-up, by plumbing lemmas until the target statement is reached. Instead, they start from the goal they want to prove and simplify it step by step. Lean supports this exact workflow with **tactic mode** (`by ...`): instead of writing the raw program yourself, you give Lean a short sequence of commands (*tactics*) that build the program for you. Here is the exact same theorem written in tactic mode:

```lean
-- Interactive proof (tactic mode)
theorem even_sq_tactic (n : ℕ) (h : IsEven n) : IsEven (n * n) := by
  rcases h with ⟨k, hk⟩   -- unpack the pair h into k and hk : n = 2 * k
  use 2 * k * k           -- pick the witness m = 2 * k * k
  rw [hk]                 -- replace n with 2 * k in the goal
  ring                    -- automatically prove the remaining algebra identity
```

In tactic mode, Lean maintains a live **proof state** as you step through the script line by line. At every point, it tracks two things: your *context* (the variables and hypotheses currently available to use) and your *open goals* (the statement you still need to prove). Each tactic reshapes that proof state:

- `rcases h with ⟨k, hk⟩` ("recursive cases") unpacks the existential assumption `h : ∃ k, n = 2 * k` into two separate pieces you can use directly: a number `k : ℕ` and the equality `hk : n = 2 * k`.
- `use 2 * k * k` commits to the concrete witness `m := 2 * k * k`, since $n^2 = (2k)^2 = 4k^2 = 2(2k^2)$. With the witness supplied, Lean drops the `∃` and simplifies the remaining goal to just the equality `n * n = 2 * (2 * k * k)`.
- `rw [hk]` ("rewrite") treats the equality `hk : n = 2 * k` as a substitution rule, substituting `2 * k` for every `n`. Your goal shrinks to `(2 * k) * (2 * k) = 2 * (2 * k * k)`.
- `ring` is an automated algebraic solver. It knows the laws of addition and multiplication, normalizes both sides of the equation, sees they are equal, and closes the goal, automatically assembling the messy chain of `Nat.mul_assoc`, `Nat.mul_comm`, and `Eq.trans` calls.

The way tactics work under the hood is through *typed holes called metavariables.* Think of a metavariable (written `?m0`, `?m1`, ...) as a temporary `TODO` placeholder inside a half-built program, except Lean remembers the exact type that placeholder must eventually have and which local variables are in scope at that spot. Every open "goal" you see in tactic mode is literally just an unfilled metavariable.

When Lean enters `by ...`, the whole proof starts as one blank placeholder `?m0` waiting for a value of type `IsEven (n * n)`. Each tactic replaces the current hole with a small skeleton of ordinary Lean code that contains a *smaller* hole inside it (or two holes if a step branches into sub-cases, like a base case and an inductive step):

```text
?m0 : IsEven (n * n)          [context: n : ℕ, h : IsEven n]
  │  rcases h with ⟨k, hk⟩    ──> fills ?m0 with:  let ⟨k, hk⟩ := h; ?m1
  ▼
?m1 : IsEven (n * n)          [context: n k : ℕ, hk : n = 2 * k]
  │  use 2 * k * k            ──> fills ?m1 with:  ⟨2 * k * k, ?m2⟩
  ▼
?m2 : n * n = 2 * (2 * k * k) [context: n k : ℕ, hk : n = 2 * k]
  │  rw [hk]                  ──> fills ?m2 with equality rewrite 
  │                                         wrapper around ?m3
  ▼
?m3 : 2 * k * (2 * k) = 2 * (2 * k * k) [context: n k : ℕ, hk : n = 2 * k]
  │  ring                     ──> fills ?m3 with a concrete algebra 
                                           proof term (0 holes left!)
```

The actual program is being assembled layer by layer inside those substitutions. Once zero open metavariables remain (`No goals`), the tactic script itself is thrown away. All that survives is that final, hole-free program - literally the same kind of object as `even_sq_term`, only constructed interactively instead of by hand. Tactics are not a separate logic engine; they are just a convenient way to generate raw proof programs.

### The Lean 4 Compiler

Lean 4 splits its compiler cleanly in two: a large, smart **front-end** that helps humans and AI find proofs, and a tiny, rigid **kernel** that checks them [1]. Everything in the front-end is allowed to be complex, and even buggy, because the kernel is the sole gatekeeper of truth (a design principle known as the [de Bruijn criterion](https://en.wikipedia.org/wiki/De_Bruijn_criterion)).

<figure>
  <img class="theme-swap img" src="/images/ai_theorem_proving/lean_compiler_pipeline_light.svg?v=3" data-light="/images/ai_theorem_proving/lean_compiler_pipeline_light.svg?v=3" data-dark="/images/ai_theorem_proving/lean_compiler_pipeline_dark.svg?v=3" alt="Diagram of the Lean 4 compiler pipeline separating the untrusted front-end on top (Parser and Macros, Elaborator filling omitted details and metavariables, and human/AI tactic loop) from the trusted core at the bottom (minimal C++ Kernel checking raw proof terms, producing compiled .olean caches verified by Lake comparator and independent checkers)." loading="lazy">
  <figcaption>Fig. 1. The Lean 4 compiler pipeline. Everything in the top zone - notations, tactics, and any AI driving them - is untrusted; it only constructs candidate raw proof terms. Only the tiny kernel at the bottom can accept a theorem as proved.</figcaption>
</figure>

Follow a `.lean` file as it moves through the pipeline. There are 4 important parts.

**Parser & Macros:** Turns human-friendly math symbols (`∀`, `∑`, `by ...`) into a structured syntax tree and expands shorthand notations into basic Lean expressions.

- Mathematicians constantly invent new symbols (`⊕`, `∘`, `∑`) with custom precedence. A [Pratt parser](https://en.wikipedia.org/wiki/Operator-precedence_parser#Pratt_parsing) stores each operator's numeric binding power (say, `+` is 65 and `*` is 70) in a lookup table and compares those numbers, so defining a new math symbol in Lean is just inserting a row into that table, and the parser understands it on the very next line. 
- Naive macros (like C's `#define swap(a, b) { int tmp = a; a = b; b = tmp; }`) break if a caller passes their own variable named `tmp`, because the macro's internal `tmp` silently hijacks it. [Hygienic macros](https://en.wikipedia.org/wiki/Hygienic_macro) prevent this by stamping every variable created inside a macro with a hidden scope tag (conceptually `tmp#42`), guaranteeing that macro expansions never collide with surrounding variable names.

**Elaborator.** This is where the heavy lifting is done. It converts incomplete human syntax into a complete, fully explicit proof program (an `Expr`) with nothing left out. It infers omitted *implicit arguments*, resolves which algebraic rules apply to a type (*typeclass resolution*, e.g., turning generic `*` on `ℕ` into `Nat.mul` and confirming `ring` applies), and runs tactics to fill every metavariable hole, as we saw above. Concretely, on one expression from `even_sq_term`:

```text
Input (surface syntax):   congrArg (· * n) hk
Output (explicit Expr):   @congrArg ℕ ℕ n (2 * k) (fun x : ℕ => Nat.mul x n) hk
```

The elaborator figures out all four omitted arguments (`ℕ`, `ℕ`, `n`, `2 * k`), resolves `*` to `Nat.mul`, and (for tactic proofs) fills every `?m` hole, handing downstream code an expression with zero guesswork left.

**Kernel (the sole trusted checker):** Once elaboration finishes, all search machinery is discarded. The kernel receives one raw, hole-free `Expr` tree built from a few primitives (constants, variables, functions `lam`, applications `app`) and checks it against the rules of the *Calculus of Inductive Constructions* in a few thousand lines of audited C++. For `even_sq_term`, stripping away syntactic sugar leaves a core tree roughly like this:

```text
lam (n : ℕ) => lam (h : IsEven n) =>
  app(Exists.elim, h, lam (k : ℕ) => lam (hk : n = 2 * k) =>
    app(Exists.intro, k * n,
      app(Eq.trans, 
          app(congrArg, lam x => x * n, hk), 
          app(Nat.mul_assoc, 2, k, n)
      )
    )
  )
```

Here `lam x => body` defines an anonymous function taking `x` and returning `body`. `app(f, ...)` calls function `f` on its arguments, `Exists.elim` is the underlying function for unpacking `let ⟨k, hk⟩ := h`, and `Exists.intro` builds the pair `⟨k * n, ...⟩`. To verify the proof, the kernel walks this tree from the innermost leaves outward, computing the type of each piece until it gets a final type for the whole expression:

- **Check each function call:** At every `app(f, args...)`, the kernel looks up `f`'s already-verified type signature (such as `congrArg`, `Nat.mul_assoc`, or `Eq.trans`), verifies that each argument has the exact type `f` requires, and computes the return type. At `Eq.trans`, for instance, it checks that the two inner proofs have types `A = B` and `B = C` with the same middle expression `B`.
- **Simplify disguised types so they can be compared:** 
    - The value `app(congrArg, lam x => x * n, hk)` has type `(lam x => x * n) n = (lam x => x * n) (2 * k)` (with the function calls left unevaluated).
    - The value `app(Nat.mul_assoc, 2, k, n)` has type `(2 * k) * n = 2 * (k * n)`. 
    - To verify that `Eq.trans` can chain them, the kernel plugs `x := 2 * k` into the function body `x * n`, reducing `(lam x => x * n) (2 * k)` to `(2 * k) * n` so the middle expressions match. 
    - Hence, `app(Eq.trans, p1, p2)` has type `(lam x => x * n) n = 2 * (k * n)`, which reduces to `n * n = 2 * (k * n)`.
    - Going up, `app(Exists.intro, k * n, ...)` has type `∃ m, n * n = 2 * m`, which matches the theorem's claimed type `IsEven (n * n)` once the kernel unfolds the definition of `IsEven`.
- **Match the final type against the theorem:** Stepping back out through the outer functions `lam (n : ℕ)` and `lam (h : IsEven n)`, the kernel infers the type of the whole tree: `∀ (n : ℕ), IsEven n → IsEven (n * n)`. If that matches the theorem's declared signature, the proof is accepted; otherwise if anything fails along the way, it's rejected.

In practice, the **elaborator** catches almost all ordinary proof bugs first, flagging type mismatches, missing hypotheses, or failed tactics with readable line-level errors before the kernel ever runs. The **kernel** is the final, independent safety net: because the elaborator and custom tactics are large and extensible, they can have bugs of their own, so the kernel re-checks the finished `Expr` from scratch and rejects anything unsound that slipped past.

**Compiled caches** (`.olean`) and `Lake`: Once the kernel signs off on a file, Lean saves the verified definitions and theorems into a compiled `.olean` file (much like an object file in C). Other files can then import those theorems in milliseconds without re-checking their proofs. **Lake**, Lean's build tool and package manager (similar to Cargo in Rust) tracks dependencies and downloads prebuilt caches so **Mathlib** (Lean's community library of hundreds of thousands of theorems [2]) loads instantly instead of rebuilding from scratch.

**Axioms and independent checkers.** Every proof rests on axioms. Lean's core logic builds on three:

- `propext` (propositional extensionality): Statements that imply each other ($P \iff Q$) count as literally equal ($P = Q$). For example, proving `IsEven n ↔ n % 2 = 0` lets you swap one for the other anywhere, making `{n | IsEven n} = {n | n % 2 = 0}`.
- `Quot.sound` (quotient soundness): Lets you glue equivalent objects into a new type where they become genuinely equal. For example, collapsing equivalent pairs `(1, 2)` and `(2, 4)` makes `1/2 = 2/4` true equality (and likewise `2 = 14` mod `12`).
- `Classical.choice` (the [Axiom of Choice](https://en.wikipedia.org/wiki/Axiom_of_choice)): If you know a type is non-empty, you may pick an element from it even without an explicit formula for computing one. For example, if you prove *"for every $x$, there exists a $y$ with $P(x, y)$,"* `Classical.choice` lets you define a function $f(x)$ choosing one such $y$ for each $x$. Together with the first two axioms, it also gives the law of excluded middle ($P \lor \neg P$), unlocking ordinary proof by contradiction.

With Lean, we also have to make sure an author (or an AI) didn't quietly change the theorem statement into something easier to prove. Public repositories like [`anthropics/formal-math`](https://github.com/anthropics/formal-math) prevent this by splitting each project into three files (the *Palomar* layout):

- `Challenge.lean`: the read-only specification stating the exact target theorem(s), with `:= by sorry` as placeholders for the proofs.
- `Solution.lean`: the completed file replacing every `sorry` with a real proof.
- `comparator.json`: a small config file naming the target theorems and listing the only allowed axioms (`["propext", "Quot.sound", "Classical.choice"]`).

An automated check (`lake comparator`) compiles both files, verifies that `Solution.lean` proves the *exact* statement declared in `Challenge.lean`, checks the axiom list, and replays the proof through the kernel.

### RL with Verifiable Rewards 

Now, enough about Lean itself. Let's see how AIs learn formal math. If you simply fine-tune a language model on human-written Mathlib code, it picks up Lean syntax quickly, but then hits a wall. Human formal math is tiny compared to web text, and imitation learning only teaches surface style, not how to invent a proof when stuck. To get past that data ceiling, modern provers turn Lean into a self-play gym:

- **Autoformalization builds the gym.** Reinforcement learning (RL) needs millions of practice problems. Translating a theorem statement from LaTeX into a Lean type is easier than proving it, so models translate huge sets of olympiad, textbook, and research problems into Lean, filter for valid non-trivial types, and mutate Mathlib definitions to create new conjectures [3].
- **RLVR (Reinforcement Learning with Verifiable Rewards) turns compilation into reward.** With Lean as the grader, proving becomes a clean pass/fail loop: the model generates a proof, and gets reward `1` if the kernel accepts it and `0` otherwise [4].
    - *Expert Iteration* tries many proofs per theorem, discards all failures, and trains only on verified winners, improving each round without reinforcing hallucinations [5].
    - *Policy-gradient RL* (such as GRPO [6]) also learns from failures by contrasting winning and failing attempts on the same goal, discovering proof habits never written in the human data.
- **Test-Time Reinforcement Learning (TTRL) adapts on the fly.** Introduced by AlphaProof [7], TTRL runs RL at test time. Given a hard unseen theorem, the prover generates thousands of simpler neighboring variants (smaller dimensions, relaxed constants, isolated sub-properties) and trains *online* against Lean to specialize in that problem's neighborhood before retrying the real target.

<figure>
  <img class="theme-swap big_img" src="/images/ai_theorem_proving/rlvr_step_light.svg" data-light="/images/ai_theorem_proving/rlvr_step_light.svg" data-dark="/images/ai_theorem_proving/rlvr_step_dark.svg" alt="Monochrome diagram of one RLVR training step on four parallel Lean proof attempts for even_sq: one passing proof (R=1), two failing proofs (R=0), and one sorry reward hack blocked by the comparator (R=0), contrasting Expert Iteration (trains only on the pass with weight +1, discards failures) against GRPO (assigns normalized advantages +1.73 to the pass and -0.58 to each failure)." loading="lazy">
  <figcaption>Fig. 2. One RLVR step on four attempts for <code>even_sq</code>: Expert Iteration trains only on the passing proof, while GRPO normalizes rewards across the group to reinforce passes and penalize failures. If every attempt fails, all updates are zero (no learning signal).</figcaption>
</figure>

Note that reward hacking is still possible inside Lean. A strict kernel cannot stop an RL agent from exploiting a careless grading script. Early runs often learn to insert `sorry` (which only prints a warning, rather than an error), declare `axiom cheat : False`, edit the theorem signature, or call `native_decide` (which trusts compiled runtime execution instead of the kernel, leaving a `Lean.ofReduceBool` axiom). Enforcing the `Challenge.lean` / `comparator.json` check closes these loopholes.

### Search and Decomposition

Training gives a model good mathematical instincts, much like studying thousands of chess games gives a player intuition for strong moves. Still, nobody solves a hard theorem in a single unbroken burst - you try an idea, see where it gets stuck, backtrack, and break the problem into smaller pieces. Modern AI provers do the same by pairing the language model with test-time search. Three main strategies have emerged:

- **Step-by-step search** (tree search $\to$ graph search). Lean's list of open goals acts like a board game: the model proposes candidate tactics, Lean checks which ones work and updates the goal, and a scoring network estimates how close each state is to `No goals`. Early systems like AlphaProof explored these branches with Monte Carlo Tree Search (MCTS) [8]. Later systems like Aristotle [9] spotted that applying two tactics in different orders, say `rw [a]` then `rw [b]`, versus `rw [b]` then `rw [a]`, lands on the exact same proof state. By hashing states and merging duplicates into a graph (*Monte Carlo Graph Search*, or MCGS) the prover solves each shared state only once. The catch is that calling Lean after every single line is slow, and step-by-step search struggles when a proof needs a high-level idea rather than a clever local tactic.
- **Whole-proof sampling and compiler repair.** Instead of pausing after every line, the model writes a complete proof in one shot, sampling hundreds of candidates in parallel on GPUs and feeding Lean's exact error messages back so the model can patch mistakes [10]. This works well for short proofs, but hits a wall as proofs grow longer. If a proof requires $m$ non-trivial steps and the probability of successfully getting each one is $p$, then you need $1/p^m$ retries on average.
- **Breaking proofs into pieces** (recursive `sorry` decomposition). This technique splits a big theorem into small helper lemmas, proves each one separately, and locks it in before moving on [11]. AI provers use Lean's `sorry` placeholder. Split a 50-step proof into ten 5-step lemmas verified independently, and a mistake in lemma #7 never breaks lemmas #1–#6. Instead of probabilities multiplying to zero, the work simply adds up, drastically reducing the retries.

<figure>
  <img class="theme-swap img" src="/images/ai_theorem_proving/mcgs_and_decomposition_light.svg?v=3" data-light="/images/ai_theorem_proving/mcgs_and_decomposition_light.svg?v=3" data-dark="/images/ai_theorem_proving/mcgs_and_decomposition_dark.svg?v=3" alt="Top: schematic comparing tree search (MCTS) duplicating identical proof state S* against graph search (MCGS) merging both paths into a single solved state. Bottom: schematic comparing a fragile 50-step monolithic chain against recursive sorry decomposition verifying the main skeleton first and solving small lemmas independently." loading="lazy">
  <figcaption>Fig. 3. Top: Graph search (MCGS) merges identical proof states $S^\star$ reached via different tactic orders, avoiding MCTS's duplicate branches. Bottom: Recursive <code>sorry</code> decomposition checks the top-level skeleton first and verifies small helper lemmas independently.</figcaption>
</figure>

Putting all three ideas together, modern proving harnesses (such as DeepSeek-Prover-V2 [12] and Seed-Prover [13]) run an automated loop that looks much more like software engineering than text generation:

1. **Sketch a blueprint.** The model plans the proof in plain English, writes a Lean skeleton declaring the key helper lemmas with `:= by sorry`, and tries to prove the main theorem assuming those lemmas hold. If the top-level glue fails to compile, the plan itself is flawed and gets revised immediately, before spending compute on dead-end lemmas.
2. **Fill in the `sorry`s in parallel.** Each `sorry` is handed to an independent sub-agent. Easy leaves fall to whole-proof sampling, graph search, or built-in automated tactics (like `omega` for integer arithmetic or `linarith` for linear inequalities); hard leaves get split recursively into even smaller sub-lemmas.
3. **Cache and reuse solved lemmas.** Every verified lemma compiles into Lean's `.olean` cache so other sub-agents can look it up and import it instead of reproving basic helper facts.
4. **Clean up after green.** Automated search tends to produce bloated proofs full of duplicate helpers. Once the proof passes, a refactoring pass trims and simplifies the code while keeping `lake comparator` green - which is how an initial 17.4-million-line Riemann Hypothesis proof was compressed to 76k lines within days.

### Conclusion

Once proofs become compiled code, mathematics starts to compound like open-source software: every verified theorem cached in `.olean` files, from Mathlib to [`anthropics/formal-math`](https://github.com/anthropics/formal-math) and DeepMind's ~28,000 formalized arXiv papers, becomes a reusable building block. And because Lean proofs are programs, the same AI-plus-kernel loop makes formal verification practical for real compilers, cryptography, and OS kernels, not just tiny microkernels.

Still, Lean checks logic, not meaning. A contradictory assumption proves anything from `False`, and a narrowed definition quietly proves a weaker claim. Humans must still audit `Challenge.lean` and its definitions, which takes days for Mathlib-native statements (`RiemannHypothesis`), and far longer for newly formalized fields like 4D lattice gauge theory.

That leaves one deeper shift: verification without understanding. For two and a half millennia, checking a proof meant comprehending it; a million-line Lean graph breaks that bond, sparking efforts like *Humanise Yang–Mills* to translate machine certainty back into human insight.

### References

[1] de Moura, Leonardo, and Sebastian Ullrich. [The Lean 4 Theorem Prover and Programming Language.](https://lean-lang.org/papers/lean4.pdf) *CADE-28* (2021).   
[2] The mathlib Community. [The Lean Mathematical Library.](https://arxiv.org/abs/1910.09336) *CPP* (2020).   
[3] Wu, Yuhuai, Albert Q. Jiang, Wenda Li, Markus N. Rabe, Charles Staats, Mateja Jamnik, and Christian Szegedy. [Autoformalization with Large Language Models.](https://arxiv.org/abs/2205.12615) *NeurIPS* (2022).   
[4] Guo, Daya, et al. (DeepSeek-AI). [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning.](https://doi.org/10.1038/s41586-025-09422-z) *Nature* 645 (2025): 633–638.   
[5] Anthony, Thomas, Zheng Tian, and David Barber. [Thinking Fast and Slow with Deep Learning and Tree Search.](https://arxiv.org/abs/1705.08439) *NeurIPS* (2017).   
[6] Shao, Zhihong, et al. (DeepSeek-AI). [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.](https://arxiv.org/abs/2402.03300) *arXiv preprint arXiv:2402.03300* (2024).   
[7] Hubert, Thomas, et al. (Google DeepMind). [Olympiad-level formal mathematical reasoning with reinforcement learning.](https://doi.org/10.1038/s41586-025-09833-y) *Nature* 651 (2026): 607–613.   
[8] Lample, Guillaume, et al. (Meta AI). [HyperTree Proof Search for Neural Theorem Proving.](https://arxiv.org/abs/2205.11491) *NeurIPS* (2022).   
[9] Achim, Tudor, et al. (Harmonic). [Aristotle: IMO-level Automated Theorem Proving.](https://arxiv.org/abs/2510.01346) *arXiv preprint arXiv:2510.01346* (2025).   
[10] First, Emily, Markus N. Rabe, Talia Ringer, and Yuriy Brun. [Baldur: Whole-Proof Generation and Repair with Large Language Models.](https://arxiv.org/abs/2303.04910) *ESEC/FSE* (2023).   
[11] Jiang, Albert Q., et al. [Draft, Sketch, and Prove: Guiding Formal Theorem Provers with Informal Proofs.](https://arxiv.org/abs/2210.12283) *ICLR* (2023).   
[12] Ren, Z. Z., et al. (DeepSeek-AI). [DeepSeek-Prover-V2: Advancing Formal Mathematical Reasoning via Reinforcement Learning for Subgoal Decomposition.](https://arxiv.org/abs/2504.21801) *arXiv preprint arXiv:2504.21801* (2025).   
[13] Chen, Luoxin, et al. (ByteDance Seed). [Seed-Prover: Deep and Broad Reasoning for Automated Theorem Proving.](https://arxiv.org/abs/2507.23726) *arXiv preprint arXiv:2507.23726* (2025).

<script>
(function () {
  const sheet = document.getElementById('theme-stylesheet');
  if (!sheet) return;
  const apply = () => {
    const dark = /\/dark\.css(\?|$)/.test(sheet.href);
    document.querySelectorAll('img.theme-swap').forEach(img => {
      const next = dark ? img.dataset.dark : img.dataset.light;
      if (img.getAttribute('src') !== next) img.setAttribute('src', next);
    });
  };
  apply();
  new MutationObserver(apply).observe(sheet, { attributes: true, attributeFilter: ['href'] });
})();
</script>

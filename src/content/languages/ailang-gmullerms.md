---
name: AILang
camp: syntactic
spans_camps: []
one_liner: "Small interpreted language that removes generation choices: SSA-numbered variables, prefix operators, one statement per line, explicit types on every bind and a canonical formatter. Unrelated to the Sunholo AILANG."
url: https://github.com/gmullerms/ailang
repo: gmullerms/ailang
paper: null
author: Gustavo Müller (gmullerms)
implementation_language: Rust
compilation_target: Interpreted (tree-walking)
license: MIT (stated in README and Cargo.toml; no LICENSE file in the repository)
maturity: working_compiler
date_appeared: 2026-02
agent_tooling:
  - "LLM_GUIDE.md (self-contained reference written to be pasted into a system prompt, with setup steps for ChatGPT, Claude and Gemini)"
  - "SPEC.md §17 code-generation guide with paired WRONG/RIGHT anti-pattern examples"
  - "Canonical formatter (`ailang fmt`) that renumbers SSA variables and reorders blocks"
  - "Static linter (`ailang lint`) for patterns that parse but fail at runtime"
  - "`--sandbox` flag restricting file, environment and network I/O"
key_idea: |
  AILang treats every choice a model makes while generating code as a source
  of drift, and removes as many as it can. Intermediate values are named
  v0, v1, v2 in order; all operators are prefix, so there is no precedence;
  every statement sits on one line; every bind carries an explicit type; and
  conditionals have one form each (`select` for two branches, `cond` for
  more). A canonical formatter rewrites any program into the single
  permitted layout, and the specification states a deterministic-execution
  guarantee.
crossrefs:
  - slug: ailang
    name: AILANG
    camp: verification
    relation: "Same name, unrelated project. Sunholo's AILANG is a Go-implemented, effect-typed functional language with capability-gated IO; this AILang is a Rust tree-walking interpreter whose lever is surface regularity (SSA names, prefix operators, one line per statement) rather than a type-and-effect system."
  - slug: llmlang
    name: LLMLang
    camp: syntactic
    relation: "Both go prefix-only to remove precedence and both strip the model's naming decisions. LLMLang replaces names with De Bruijn indices and single-character operators for density; AILang keeps readable operator symbols and numbers its locals v0, v1, v2, accepting more tokens in exchange for explicit types on every line."
  - slug: codong
    name: Codong
    camp: syntactic
    relation: "Same 'one way to write it' diagnosis and the same delivery mechanism, a Markdown reference with correct and incorrect examples meant for the model's context. Codong keeps conventional infix syntax and adds structured JSON errors with repair fields; AILang changes the surface itself and leaves error output as plain text."
  - slug: ilo
    name: ilo
    camp: syntactic
    relation: "Both let models shape the language. ilo runs scripted agent sessions and files their failures as bugs against measured token cost; AILang's roadmap records suggestions from Grok, ChatGPT, Gemini and Claude in an accept/reject table, without published measurements."
history:
  - when: "Feb 2026"
    what: "Initial commit on 17 February, tagged v0.1.0 the next day, with the specification, manifesto, examples and Rust interpreter."
  - when: "Feb 2026"
    what: "v0.8.0 tagged on 23 February after a run of additions that included `cond`, tail-call optimisation, modules, FFI, the canonical formatter and the sandbox flag."
  - when: "Mar 2026"
    what: "v0.9.0 tagged on 17 March, adding the static linter; this is the most recent commit in the repository."
---

## The thesis.

AILang's manifesto opens with a claim about the user: "Every programming language in existence was designed for the same user: a human sitting at a keyboard." Its answer is to treat every choice a model makes while writing code (what to call a variable, how to parenthesise an expression, which of several conditional forms to use, how to break a line) as a fork in generation that can later produce inconsistency. The language removes those forks one by one.

<p class="pullquote">Every feature designed for human ergonomics is a tax on AI efficiency.</p>

Locals are not named; they are numbered `v0`, `v1`, `v2` in order of appearance, so the manifesto counts "1 (the function name itself)" as the only naming decision inside a function. Operators are prefix, so precedence does not exist. Every statement occupies exactly one line, and every bind carries its type. Much of the design is attributed to models rather than to the author. The manifesto closes with "Built by an AI, for AI", and `TODO.md` records the roadmap as consolidated from reviews by Grok, ChatGPT, Gemini and Claude, with each suggestion marked accepted, noted or rejected and a one-line reason given.

## What it looks like.

<div class="code-sample">
  <div class="code">
<pre><span class="cm">-- LeetCode #509: Fibonacci Number</span>
<span class="kw">#fn</span> fib_step <span class="ty">:[i32]</span> acc<span class="ty">:[i32]</span> unused<span class="ty">:i32</span>
  v0 <span class="ty">:i32</span> = <span class="kw">call</span> get acc <span class="num">0</span>
  v1 <span class="ty">:i32</span> = <span class="kw">call</span> get acc <span class="num">1</span>
  v2 <span class="ty">:i32</span> = <span class="op">+</span> v0 v1
  = [v1 v2]
<!-- -->
<span class="kw">#fn</span> fib <span class="ty">:i32</span> n<span class="ty">:i32</span>
  v0 <span class="ty">:bool</span> = <span class="op">&lt;=</span> n <span class="num">0</span>
  v1 <span class="ty">:bool</span> = <span class="op">==</span> n <span class="num">1</span>
  v2 <span class="ty">:[i32]</span> = <span class="kw">call</span> range <span class="num">0</span> n
  v3 <span class="ty">:[i32]</span> = <span class="kw">fold</span> v2 [<span class="num">0</span> <span class="num">1</span>] fib_step
  v4 <span class="ty">:i32</span> = <span class="kw">call</span> get v3 <span class="num">0</span>
  v5 <span class="ty">:i32</span> = <span class="kw">select</span> v1 <span class="num">1</span> v4
  v6 <span class="ty">:i32</span> = <span class="kw">select</span> v0 <span class="num">0</span> v5
  = v6
<!-- -->
<span class="kw">#test</span> fib_10
  <span class="kw">assert</span> <span class="op">==</span> (<span class="kw">call</span> fib <span class="num">10</span>) <span class="num">55</span></pre>
  </div>
  <p class="caption">From the repository's <code>examples/05_fibonacci.ai</code>, trimmed to one test. Block sigils (<code>#fn</code>, <code>#test</code>) sit at column 0, every bind is a typed SSA name, every operator is prefix, and iteration goes through <code>fold</code> because the language has no loops.</p>
</div>

## Distinctive moves.

- **Numbered locals instead of names.** SSA-style `v0..vN` bindings are the language's headline move. The formatter renumbers them, so two agents editing the same function converge on the same text.
- **One canonical form, enforced by tooling.** `ailang fmt` renames SSA variables, fixes indentation at two spaces, and reorders top-level blocks to `#use` → `#const` → `#fn` → `#test` → `#err` → `#entry`. The README describes the formatter as idempotent.
- **One line per statement, single-expression lambdas.** The README states "Every statement is one line. No exceptions." Multi-step logic inside `map` or `fold` has to be lifted into a named `#fn`.
- **Lazy `select` as the only branch.** Binds evaluate eagerly, so a recursive call placed in a bind runs regardless of the condition. The spec documents this as the "eager evaluation trap", and the linter added in v0.9 exists to catch it.
- **Errors as values with per-function handlers.** `error` creates an error value, a postfix `?` propagates it, and a top-level `#err fname` block supplies a fallback when that function fails.
- **Tests in the source file.** `#test` blocks run under `ailang test`, which skips `#entry` so interactive programs remain testable.

## Maturity.

A Rust tree-walking interpreter with a REPL, formatter, linter, module system, JSON and HTTP builtins, and a `libloading`-based FFI for calling C functions from shared libraries. The README reports 266 unit tests and 28 integration tests, and CI runs on Ubuntu and Windows. Examples range from LeetCode problems to a Tetris clone and a Connect 4 game. The repository's commit history runs from 17 February to 17 March 2026, with three tags (v0.1.0, v0.8.0, v0.9.0), and has not moved since. The roadmap lists a bytecode VM, an optional WebAssembly target, agent primitives, a transpiler to and from Python, and an LLM code-generation benchmark against Python, JavaScript and Rust as open items; no benchmark results are published.

Two places where the design strains against its own text. The spec's deterministic-execution section states "There is no implicit randomness", while the builtin table includes `random`, `sleep`, `read_key` and HTTP calls; the guarantee holds only for programs that avoid them. And the manifesto's own Kadane example breaks a `fold` lambda across two lines, which §17 of the spec lists as a parse error.

## Agent tooling.

The primary agent surface is `LLM_GUIDE.md`, a single document written to be pasted into a system prompt, with the builtin reference, the critical rules, worked examples, and setup steps for ChatGPT, Claude, Gemini and raw API use. SPEC.md §17 is a code-generation guide organised as WRONG/RIGHT pairs for the mistakes the author reports models making (multi-statement lambdas, multi-line statements, recursive calls in binds), and two commit messages tie guide changes to specific ChatGPT and Grok test failures. `ailang lint` exits non-zero on those patterns, `ailang fmt` normalises output, `--sandbox` restricts file, environment and network I/O, and `--verbose` traces execution to stderr. There is no AGENTS.md, CLAUDE.md, MCP server or structured-JSON diagnostic output; error messages are plain text.

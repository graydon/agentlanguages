---
name: Turn
camp: orchestration
spans_camps: []
one_liner: "Compiled, actor-based language for agentic software. Struct-typed `infer` calls, a `confidence` operator, Erlang-style agent processes with per-actor context windows, opaque credential handles, and durable checkpointing on a Rust bytecode VM."
url: https://github.com/ekizito96/Turn
repo: ekizito96/Turn
paper: https://arxiv.org/abs/2603.08755
author: Muyukani Kizito (Turn Lang / Prescott Data)
implementation_language: Rust
compilation_target: Bytecode (stack-based Rust VM)
license: MIT
maturity: working_compiler
date_appeared: 2026-02
agent_tooling: []
key_idea: |
  Turn treats the invariants that agent frameworks leave as convention
  (bounded context, typed model output, credential isolation, durable state)
  as language and VM primitives. `infer Struct { prompt }` derives a JSON
  Schema from a struct at compile time and binds a value of that type; a
  `confidence` operator branches on provider-reported certainty. Each agent
  is an Erlang-style actor with its own context window, memory and mailbox,
  credentials are opaque `Identity` handles injected by the host, and the VM
  checkpoints at suspension points so a crashed process resumes from a
  journal of its effects.
crossrefs:
  - slug: boruna
    name: Boruna
    camp: orchestration
    relation: "Closest neighbour: both are Rust bytecode VMs that put LLM calls and other effects under runtime control and make replay possible. Boruna's unit is a DAG of declared, policy-gated steps with hash-chained evidence bundles; Turn's unit is an Erlang-style actor with its own context window and mailbox, and its journal is aimed at crash recovery rather than audit."
  - slug: vera
    name: Vera
    camp: verification
    relation: "Both make the model call a typed language construct. Vera tracks <code>&lt;Inference&gt;</code> as an effect that a pure function cannot perform and discharges contracts with Z3; Turn types the result of each call against a struct-derived JSON Schema and stays dynamically typed elsewhere, by what the paper calls targeted strictness."
  - slug: quasar
    name: Quasar
    camp: orchestration
    relation: "Same instinct to make model uncertainty part of the program, different machinery. Quasar wraps outputs in conformal prediction sets with a target error rate; Turn exposes the provider's own reported confidence as an <code>Uncertain</code> value and lets the program branch on it."
  - slug: pel
    name: Pel
    camp: orchestration
    relation: "Both locate agent security in the language rather than in a sandbox. Pel makes the grammar the capability surface, so an action it cannot express cannot be taken; Turn lets the program express the action but hands it only an unforgeable <code>Identity</code> handle, so the secret itself never enters agent memory."
history:
  - when: "Feb 2026"
    what: "First public commits on 17 February: design mandate, minimal core, grammar and runtime spec; v0.1.0 tagged the same day."
  - when: "Mar 2026"
    what: "v1.0.0 tagged on 2 March with `infer`, `confidence`, `spawn_link`/`receive`, `remember`/`recall` and WASM provider drivers; licence moved from Apache 2.0 to MIT."
  - when: "Mar 2026"
    what: "\"Turn: A Language for Agentic Computation\" posted to arXiv (2603.08755) on 7 March."
  - when: "Sep 2026"
    what: "The changelog records 2.0.0 on 17 September, adding a provider-neutral `decide` effect for bounded decision models, bundled drivers and a `--sandbox` mode; a durable effect journal follows on main."
---

## The thesis.

Turn's diagnosis, set out in its arXiv paper, is that agentic programs built on Python or TypeScript frameworks encode their critical invariants as library conventions: context is a list that overflows or truncates silently, model output is a string parsed in hope, state is scattered, long-running agents die with their process, and API keys sit in memory that the model's tool calls can reach. The author reports that these failure modes surfaced while building production agent systems at Prescott Data. Turn's answer is a language whose execution model is the agent: the core unit is a *turn*, a function-like body with implicit access to a context window, persistent memory and a mailbox.

<p class="pullquote">Autonomous agents are not a pattern you implement; they are the execution model.</p>

The language is deliberately hybrid. Values are dynamically typed, but struct definitions generate schemas at compile time, and strictness is applied where the paper locates the most entropy (model output) and the most risk (credentials and API contracts).

## What it looks like.

<div class="code-sample">
  <div class="code">
<pre><span class="kw">struct</span> <span class="ty">FundamentalThesis</span> { valuation_signal: <span class="ty">Str</span>, conviction: <span class="ty">Num</span>, thesis: <span class="ty">Str</span> };
<!-- -->
<span class="kw">let</span> run_fundamental_analyst = <span class="kw">turn</span>(snap: <span class="ty">MarketSnapshot</span>) -&gt; <span class="ty">FundamentalThesis</span> {
    <span class="kw">let</span> prior = <span class="kw">recall</span>(<span class="str">"investment memo "</span> <span class="op">+</span> snap.ticker);
    <span class="kw">context</span>.append(<span class="str">"Prior notes: "</span> <span class="op">+</span> prior);
    <span class="kw">let</span> thesis = <span class="kw">infer</span> <span class="ty">FundamentalThesis</span> { <span class="str">"Senior equity analyst thesis for "</span> <span class="op">+</span> snap.ticker; };
    <span class="kw">if</span> <span class="kw">confidence</span> thesis <span class="op">&lt;</span> <span class="num">0.7</span> {
        <span class="kw">return</span> <span class="ty">FundamentalThesis</span> {
            valuation_signal: <span class="str">"FAIR"</span>,
            conviction: <span class="num">4.0</span>,
            thesis: <span class="str">"Low confidence execution. Reverting to neutral fair value."</span>
        };
    }
    <span class="kw">remember</span>(<span class="str">"investment memo "</span> <span class="op">+</span> snap.ticker, thesis.thesis);
    <span class="kw">return</span> thesis;
};
<!-- -->
<span class="kw">let</span> analyst_pid = <span class="kw">spawn_link</span> <span class="kw">turn</span>() { <span class="kw">return</span> call(run_fundamental_analyst, snap); };
<span class="kw">let</span> sig = <span class="kw">receive</span>;</pre>
  </div>
  <p class="caption">Adapted from the repository's <code>investment_committee.tn</code>, the paper's running example. The struct is the schema for <code>infer</code>; <code>confidence</code> gates a deterministic fallback; the analyst runs as a linked actor whose result arrives in the parent's mailbox.</p>
</div>

## Distinctive moves.

- **Typed inference.** `infer T { prompt }` sends a JSON Schema generated from struct `T` with the request. The paper states a type rule (T-Infer) and a theorem that a completed `infer` binds a structurally conforming value. Model calls go through WebAssembly provider drivers that hold no host imports, so a driver cannot reach the network or environment itself.
- **Confidence as a value.** Providers that expose certainty return `Uncertain(value, confidence)`; the paper specifies a product rule for arithmetic and a minimum rule for `and`, and `confidence x` is a bytecode instruction.
- **Agents as actors.** `spawn`, `spawn_link`, `spawn_each`, `send`, `receive` and `gather` adapt Erlang's model. Each process gets an isolated three-tier context (system, working window, episodic overflow) ordered to place the system prompt and the most recent items at the ends of the window, which the paper ties to "Lost in the Middle" recall results.
- **Capabilities for credentials.** `grant identity::oauth("google_workspace")` returns an opaque `Identity` handle that cannot be coerced to a string, serialised or echoed; the Rust host injects the real token at the HTTP boundary.
- **Durable execution.** VM state serialises at suspension points, and the current main branch records every tool, inference and decision call in an effect journal so a restarted process reuses committed outcomes instead of repeating them.

## Maturity.

Turn ships a working compiler, a VM, a standard library written in Turn, an LSP server, a VS Code syntax extension, and bundled WebAssembly drivers for seven generative providers plus one decision-model provider, with v1.0.0 and 2.0.0 releases recorded in the changelog. The paper's evaluation consists of Rust integration tests (it reports 105 of 105 passing) covering credential opacity, the confidence algebra, context ordering, memory scaling and checkpoint fidelity, measured on a single machine; it does not report task-level results from agents built in Turn.

The README is more cautious than the March paper in several places. The paper describes the VM validating model output and re-prompting up to three times; the README states that drivers with strict structured-output support enforce the schema and other drivers must report malformed responses as errors. The paper gives providers without a confidence signal a default of 0.5; the README states that such values stay unwrapped rather than receive a fabricated score. The paper calls the OpenAPI schema adapter shipped; the README labels `use schema::openapi` experimental and not yet wired into the stable runner, with GraphQL and FHIR as design targets. The project's launch notes add that `decide` results are currently typed `Any` and actor scheduling is local, not distributed. The project has a single author.

## Agent tooling.

Turn is a language for writing agent programs; neither the paper nor the README frames LLMs as the intended authors of Turn source, and the repository carries no AGENTS.md, SKILL.md or MCP server. The closest machine-facing surfaces are operational: `turn inspect` prints a suspended agent's context, memory, mailbox and supervisor tree, `turn effects --json` exports the effect journal, `turn doctor` reports provider configuration, and `turn serve` exposes an HTTP server for remote execution. The project's website at turn-lang.dev, linked from the README, was not reachable when this entry was written.

---
name: Nudge
camp: orchestration
spans_camps: [verification]
one_liner: "Typed language for writing LLM agents. Model output schemas are language types, effects such as LLM and Tool appear in every signature, budgets are per-call contracts, and every run's trace doubles as a replayable test. A language for humans authoring agents."
url: https://github.com/NekomyaDev/nudge
repo: NekomyaDev/nudge
paper: null
author: NEKOMYA (NekomyaDev)
implementation_language: Rust
compilation_target: Native bytecode VM; Python and TypeScript via codegen; WebAssembly (WASI replay runtime)
license: Apache-2.0
maturity: working_compiler
date_appeared: 2026-07
agent_tooling:
  - "`--json` output on check, cost, lint, fmt, trace-diff, explain and other nudgec subcommands"
  - stable diagnostic codes (E0xxx errors, W000x prompt lints)
  - LSP server (nudgec lsp) and VS Code extension
  - MCP client (tools declared against stdio MCP servers)
  - "MCP server: `nudgec mcp` exposes a program's functions as MCP tools over stdio"
  - A2A agent-card export
key_idea: |
  Nudge is for humans authoring agent programs rather than for agents
  authoring general code; it qualifies through the catalogue's criterion of
  first-class effect declarations for model calls. An `llm"""..."""` block
  is an expression whose `with { schema, budget, retry }` clause makes the
  output a language type, the spend a contract and malformed output a
  repair round. Effects (LLM, Tool, IO, Workspace, Process and others) are
  declared with `uses`, and functions without a `uses` clause are checked
  pure. Every run writes a JSONL trace, and a `test` block can replay one
  at zero token cost.
crossrefs:
  - slug: lumen
    name: Lumen
    camp: orchestration
    relation: "Closest design relative, and the same audience: both are languages for humans writing agent workflows, with model and tool calls declared in the signature. Lumen enforces determinism with a compile-time <code>@deterministic</code> mode and grants; Nudge enforces spend with per-call USD budgets and gets determinism by replaying recorded traces."
  - slug: boruna
    name: Boruna
    camp: orchestration
    relation: "Shared intuition that every model call should be recorded and replayable. Boruna builds hash-chained evidence bundles for audit; Nudge turns the recorded trace into a regression test, so a <code>test</code> block asserts on cost and output of a replayed run."
  - slug: vera
    name: Vera
    camp: verification
    relation: "Cross-camp on typed model calls. Vera's <code>&lt;Inference&gt;</code> effect sits inside a language meant for agents to write, with Z3-checked contracts on every function; Nudge's <code>LLM</code> effect sits inside a language meant for people writing agents, and its contracts cover output schema and spend rather than functional correctness."
  - slug: marsha
    name: Marsha
    camp: orchestration
    relation: "Opposite placement of the model. Marsha puts the LLM in the compiler, generating Python from an English specification; Nudge keeps the compiler deterministic and treats the LLM as a typed, budgeted effect at runtime."
history:
  - when: "Jul 2026"
    what: "First commit (16 Jul) and v1.0.0 tag with the lexer, parser, type checker and Python and TypeScript backends. v1.1.0 adds the LSP and A2A agent-card export; v1.2.0 (29 Jul) adds live providers, trace viewer and diff, and Prompt Clippy lints. Announced on DEV the same day."
  - when: "Sep 2026"
    what: "v1.2.1 (26 Sep)."
  - when: "Oct 2026"
    what: "v1.4.0 (26 Oct) adds a 140-lesson interactive curriculum (<code>nudgec learn</code>) and browser-automation effects."
---

## The thesis.

Nudge locates the trouble with production agents in the glue code around the model: prompts parsed by hand, tool calls wrapped in try/except, no replay, no cost ceiling, no regression tests. Its answer moves each of those concerns into the language. A prompt is an expression, the shape of the answer is a type, the side effects are part of the signature, and the spending limit is a clause the compiler reads.

<p class="pullquote">Don't parse your agents. Nudge them.</p>

Like Lumen, Nudge is a language for people writing agents rather than one designed for agents to write. Its design document names its audience as "compiler implementers, language designers, early adopters", and nothing in the repository addresses coding agents as authors. It sits in the catalogue on the orchestration-camp criterion of first-class, typed effect declarations for model calls.

## What it looks like.

<div class="code-sample">
  <div class="code">
<pre><span class="kw">type</span> <span class="ty">Finding</span> = { claim: <span class="ty">string</span>, source: <span class="ty">Url</span>, confidence: <span class="ty">float</span> <span class="ct">@range(0, 1)</span> }
<!-- -->
<span class="kw">tool</span> web_search(q: <span class="ty">string</span>) -&gt; [<span class="ty">SearchResult</span>] { <span class="kw">impl</span>: mcp(<span class="str">"search"</span>).web(q)  side_effects: none }
<!-- -->
<span class="kw">fn</span> analyze(q: <span class="ty">string</span>, hits: [<span class="ty">SearchResult</span>]) -&gt; [<span class="ty">Finding</span>] <span class="kw">uses</span> <span class="ct">LLM</span> {
    <span class="kw">llm</span><span class="str">"""Extract verifiable findings (claim, source, confidence) about <span class="sl">{q}</span> from: <span class="sl">{hits}</span>"""</span>
    <span class="kw">with</span> { schema: [<span class="ty">Finding</span>], model: <span class="str">"anthropic:sonnet-4.6"</span>, budget: <span class="num">0.03</span> <span class="ty">USD</span>, retry: <span class="num">2</span> <span class="kw">with</span> repair }
}
<!-- -->
<span class="kw">fn</span> run(question: <span class="ty">string</span>) -&gt; <span class="ty">Report</span> <span class="kw">uses</span> <span class="ct">LLM</span>, <span class="ct">Tool</span> {
    <span class="kw">let</span> angles: [<span class="ty">string</span>] = <span class="kw">llm</span><span class="str">"""3 search angles for: <span class="sl">{question}</span>"""</span>
    <span class="kw">with</span> { schema: [<span class="ty">string</span>], budget: <span class="num">0.005</span> <span class="ty">USD</span>, retry: <span class="num">1</span> <span class="kw">with</span> repair }
    <span class="kw">let</span> hits = <span class="kw">par map</span> angles |a| -&gt; web_search(a)
    <span class="kw">let</span> found = <span class="kw">par map</span>(angles zip hits, concurrency = <span class="num">3</span>) |(a, h)| -&gt; analyze(a, h)
    <span class="kw">llm</span><span class="str">"""Merge these findings: <span class="sl">{found}</span>. Question: <span class="sl">{question}</span>. List remaining gaps."""</span>
    <span class="kw">with</span> { schema: <span class="ty">Report</span>, model: <span class="str">"anthropic:sonnet-4.6"</span>, budget: <span class="num">0.04</span> <span class="ty">USD</span>, retry: <span class="num">3</span> <span class="kw">with</span> repair }
}
<!-- -->
<span class="kw">test</span> <span class="str">"run stays within budget on recorded trace"</span> {
    <span class="kw">let</span> t = replay(<span class="str">"traces/demo_run.jsonl"</span>)
    <span class="kw">assert</span> t.cost_usd &lt; <span class="num">0.25</span>
    <span class="kw">assert</span> len(t.output.findings) &gt;= <span class="num">3</span>
}</pre>
  </div>
  <p class="caption">Abridged from <code>examples/research_agent.ndg</code>. The <code>schema</code> clause ties each model call to a declared type, <code>@range</code> refinements apply to model output, <code>uses</code> names the effects, and the <code>test</code> block replays a recorded trace instead of calling a provider.</p>
</div>

## Distinctive moves.

- **Schema as type.** The `schema:` clause of an `llm` block must be compatible with the function's declared return type, checked at compile time. At runtime, output that fails the schema or a refinement such as `@range(0, 1)` triggers a repair round, up to the `retry` count.
- **Budget as contract.** Each call site carries a USD `budget`; repair rounds share it, and exceeding it raises `BudgetExceeded`. `nudgec cost` reports a static worst-case and expected cost per function by summing literal budgets along each path, and marks non-literal budgets as dynamic.
- **Effects in the signature.** The README lists fourteen effects, from `LLM`, `Tool` and `IO` to `Workspace`, `WorkspaceDelete`, `Process` and `Browser`. Calling an undeclared effect is error E0301; deletion needs its own effect, and process execution is denied unless grants allow it.
- **Traces as tests.** Every run writes an open JSONL trace format (NTF v1). `replay()` inside a `test` block reruns against the trace with no provider calls, and `nudgec trace-diff --fail-on-regression` gates CI on cost or behaviour changes.
- **Parallelism and resumption in the language.** `par map`, `par race` and `par all` are syntax, and a crashed run can resume from its last checkpoint using the recorded trace prefix.

## Maturity.

A Rust workspace (compiler, runtime and a standalone agent binary) under Apache-2.0. The announcement post describes the project as MIT-licensed, but the LICENSE file, Cargo manifest and README badge all state Apache-2.0. The first commit is dated 16 July 2026, and tagged releases run from v1.0.0 that month to v1.4.0 in October 2026. Programs run on a native bytecode VM, or compile to Python (with a standard-library-only runtime) or TypeScript, and a replay-only WASI runtime targets browsers and edge platforms. By default everything runs against a deterministic fake provider, so the examples and tests need no API key; the changelog lists OpenAI, Anthropic, Gemini, Groq, Mistral, Ollama and others as live providers. Commits come almost entirely from the author, with a handful of outside contributions. The early announcement describes the compiler as having no dependencies; the current `nudgec` crate depends on `serde`, `serde_json` and `bincode`.

## Agent tooling.

The tooling targets the agents Nudge programs *are*, not agents writing Nudge. `nudgec` ships an LSP server and a VS Code extension, and most subcommands (`check`, `cost`, `lint`, `fmt`, `explain`, `trace-diff`, `eval`) accept `--json`, which gives an agent operating the toolchain structured diagnostics with stable error codes. Programs declare tools against stdio MCP servers, and in the other direction `nudgec mcp` serves a program's functions as MCP tools that any MCP-speaking agent can call. The compiler can also export an A2A agent card, and the Python runtime emits OpenTelemetry spans. There is no AGENTS.md, CLAUDE.md, SKILL.md or llms.txt in the repository.

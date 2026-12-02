---
name: NXL
camp: syntactic
spans_camps: []
one_liner: "Compresses agent code by swapping keywords for Unicode MetaGlyph symbols (→ ∈ ⇒ ∩ ¬ ∘), a schema-once tabular data notation, and bracketed shorthand for memory, tool, LLM and sub-agent calls. Interpreted in TypeScript; transpiles to Python and JavaScript."
url: https://nexus-prime.cfd/nxl
repo: sir-ad/NXL
paper: null
author: Adarsh Agrahari (sir-ad)
implementation_language: TypeScript
compilation_target: Tree-walking interpreter; transpiles to Python and JavaScript
license: MIT
maturity: early_implementation
date_appeared: 2026-04
agent_tooling:
  - "Bracketed agent shorthand (mem?/mem!, tool!, llm@, hire!) dispatched to a runtime enabled by `nxl run --agent`"
  - "`nxl tokens --compare` CLI command (character-based token estimate)"
  - "Python/JavaScript → NXL compressor package"
key_idea: |
  NXL treats token count as the cost to minimise and attacks it with five stacked techniques: Unicode "MetaGlyph" operators for pipelines, membership, implication, intersection, negation and composition; TOON, a tabular notation that declares field names once and then sends bare rows; AST folding that collapses bodies to `...` signatures; bracketed domain shorthand such as `mem?[...]` and `llm@[...]` for agent operations; and a custom BPE vocabulary. The README headline claims a 70% token reduction; the repository's own benchmark table reports 52.1% combined, computed with a heuristic estimator rather than a model tokeniser.
crossrefs:
  - slug: nerd
    name: NERD
    camp: syntactic
    relation: "Same diagnosis, opposite bet. NERD replaces every symbol with an English keyword on the claim that BPE tokenisers fragment punctuation; NXL replaces keywords with Unicode symbols on the claim that models already know them from training data. Both ship LLM-call primitives in the surface syntax, and neither backs its token claim with a real-tokeniser count published alongside it."
  - slug: ilo
    name: ilo
    camp: syntactic
    relation: "Same goal, different evidence standard. ilo argues design changes against measured token cost and publishes the spec-loading overhead that eats into its savings; NXL's figures come from a characters-per-token heuristic in its benchmark script, and the README headline exceeds the number its own table reports."
  - slug: pel
    name: Pel
    camp: orchestration
    relation: "Both put agent operations into the grammar. Pel makes the grammar the capability boundary, so an action the grammar cannot express cannot happen; NXL's <code>tool!</code>, <code>llm@</code> and <code>hire!</code> shorthands exist to save tokens, and dispatch to whatever the runtime registry provides with no capability gating."
history:
  - when: "April 2026"
    what: "Initial public commit and v0.1.0 on 13 April: parser, TOON serialiser, Python/JavaScript transpiler, compressor, BPE tokeniser package and CLI."
  - when: "April 2026"
    what: "v0.2.0 released 14 April, adding a tree-walking interpreter, closures, pattern matching and the agent runtime behind mem/tool/llm/hire."
  - when: "April 2026"
    what: "v0.3.0 released later on 14 April, adding a gradual type checker, a module system, an extended standard library, fmt/lint commands and a partial self-hosted lexer."
---

## The thesis.

NXL frames agent code as a token bill. The README opens by claiming that agents "routinely burn 60-80% of their token budget on syntactic overhead" and that languages "designed for humans, not machines" are the cause. The syntactic-camp response here is compression on several layers at once: replace keywords with mathematical symbols, replace repeated JSON keys with a schema-once table, replace method bodies with folded signatures, and replace agent API calls with one-glyph shorthand.

<p class="pullquote">Same semantics. 70% fewer tokens.</p>

That headline needs reading against the repository. The README's own benchmark table reports a 58.5% token reduction on an agent-instructions corpus, 44.2% on a JSON-to-TOON data payload, and 52.1% combined. Those numbers come from `benchmarks/run-benchmark.ts`, whose `estimateTokens` function splits on whitespace and punctuation and charges roughly one token per four characters of each word; its own comment calls it "a rough approximation; real tokenizer would be more accurate." The `nxl tokens` CLI command uses a flat characters-divided-by-four estimate. No count from a model tokeniser accompanies the 70% figure, and the "95%+ semantic equivalence" badge has no matching measurement in the repository beyond a TOON round-trip test.

## What it looks like.

<div class="code-sample">
  <div class="code">
<pre><span class="cm">// Functions (no keyword — saves tokens)</span>
fib(n): n <span class="op">&lt;</span> <span class="num">2</span> <span class="op">?</span> n : fib(n <span class="op">-</span> <span class="num">1</span>) <span class="op">+</span> fib(n <span class="op">-</span> <span class="num">2</span>)
<!-- -->
<span class="cm">// For loop + pattern matching</span>
classify(x): <span class="kw">match</span> x
  <span class="op">|</span> <span class="num">0</span> <span class="op">→</span> <span class="str">"zero"</span>
  <span class="op">|</span> n <span class="kw">if</span> n <span class="op">&lt;</span> <span class="num">0</span> <span class="op">→</span> <span class="str">"negative"</span>
  <span class="op">|</span> _ <span class="op">→</span> <span class="str">"positive"</span>
<!-- -->
<span class="kw">for</span> i <span class="op">∈</span> [<span class="num">0</span>, <span class="op">-</span><span class="num">1</span>, <span class="num">5</span>] {
  print(classify(i))
}
<!-- -->
<span class="cm">// Agent primitives (--agent flag)</span>
<span class="ct">mem!</span>[<span class="str">"NXL is built for agents"</span>]
results = <span class="ct">mem?</span>[<span class="str">"agents language"</span>]
weather = <span class="ct">tool!</span>[<span class="str">"get_weather"</span>, city=<span class="str">"SF"</span>]
answer = <span class="ct">llm@</span>[prompt=<span class="str">"What is NXL?"</span>, model=<span class="str">"gpt-4o-mini"</span>]</pre>
  </div>
  <p class="caption">From the README's "NXL in 60 seconds". Functions are declared without a keyword, <code>∈</code> and <code>→</code> stand in for <code>in</code> and match arms, and the four agent shorthands for memory insert, memory search, tool call and LLM call only resolve under <code>nxl run --agent</code>.</p>
</div>

## Distinctive moves.

- **Symbols instead of words.** Six "MetaGlyph" operators (`→ ∈ ⇒ ∩ ¬ ∘`) carry pipeline, membership, implication, intersection, negation and composition. The README claims models "already know them from training data" and promises "ASCII fallbacks for every symbol"; the lexer accepts `->`, `=>`, `&&` and `|>`, but the README's own symbol table lists no ASCII form for `∈`, and the keyword table has no `in`. This is the reverse of NERD's bet, and how these glyphs tokenise under a given model's BPE is the open empirical question the benchmark does not settle.
- **TOON for data.** `agents[3]{id,status,tasks}:` declares a row schema once, then sends comma-separated rows. A standalone serialiser/deserialiser package ships with round-trip tests.
- **AST folding.** `Agent{id,role,capabilities}{ execute(task:Task): ... }` shows structure and elides bodies, aimed at context windows rather than execution.
- **Agent operations as punctuation.** `mem!`/`mem?` hit an in-memory vector store built on hash embeddings, `tool!` dispatches to a registry of TypeScript functions, `llm@` calls a model, and `hire!` spawns a child interpreter with an isolated environment. The README states the shorthand set is extensible via `.nxlrc`.
- **Two directions of translation.** A compiler package emits Python or JavaScript from NXL, and a compressor package goes the other way, from Python or JavaScript into NXL.

## Maturity.

Early implementation, MIT-licensed, written in TypeScript as a pnpm/Bun monorepo. The public history covers three days: the first commit and v0.1.0 on 13 April 2026, v0.2.0 and v0.3.0 on 14 April, and README cleanup on 15 April, with no commits since. In that window the project went from a transpile-only syntax layer to a tree-walking interpreter, a gradual type checker, a module system, `fmt`/`lint`/`check` commands and a partial self-hosted lexer that, per its own roadmap, does not yet handle the MetaGlyph symbols. The v0.3.0 commit message reports 244 passing tests at v0.3.0; the README badge still reads 168. The LLM runtime uses the Anthropic SDK and an `ANTHROPIC_API_KEY`, returning a stub string when none is set, while a later commit that set out to remove provider-specific references changed its default model name to `gpt-4o-mini`; the agent demo still names a Claude model.

## Agent tooling.

No AGENTS.md, CLAUDE.md, SKILL.md, llms.txt or MCP server ships in the repository, and diagnostics are human-formatted rather than structured JSON. The agent-facing surface sits in the language itself: the `mem`/`tool`/`llm`/`hire` shorthand and the `--agent` runtime that wires it up. Alongside sits `nxl tokens --compare`, which reports a character-based token estimate against an original file, and the compressor, which can turn existing Python or JavaScript into NXL for inclusion in a prompt.

---
name: SimPy
camp: syntactic
spans_camps: []
one_liner: "ISSTA 2024 paper proposing 'AI-oriented grammar': Python with keywords and layout replaced by single-token placeholders and redundant delimiters removed. It parses to the same AST as Python, so models write SimPy while humans keep Python."
url: https://arxiv.org/abs/2404.16333
repo: v587su/SimPy
paper: https://arxiv.org/abs/2404.16333
author: Zhensu Sun, Xiaoning Du, Zhou Yang, Li Li, David Lo
implementation_language: Python (converter) with a tree-sitter grammar
compilation_target: Python AST (lossless round-trip to and from Python source)
license: None stated (research artefact repository has no LICENSE file)
maturity: research_paper
date_appeared: 2024-04
agent_tooling: []
key_idea: |
  The paper argues that models have become a third audience for programming languages, alongside machines and humans, and that the readability tokens Python spends on humans are wasted when a model writes the code. SimPy rewrites Python's grammar by heuristic rules: indentation and newlines become <block_start>, <block_end> and <line_sep>; keywords and operators become dedicated placeholders added to the tokeniser vocabulary; redundant delimiters such as parameter parentheses and colons are dropped. Every SimPy program parses to the same AST as its Python counterpart, so a converter (the paper's DualCode framework) lets the model generate SimPy while humans read and edit Python.
crossrefs:
  - slug: nerd
    name: NERD
    camp: syntactic
    relation: "Same token-economics diagnosis, opposite direction. NERD replaces symbols with English words on the bet that existing tokenisers handle words cheaply; SimPy replaces keywords and layout with new placeholder tokens added to the tokeniser vocabulary, and accepts that models must be trained on them."
  - slug: sever
    name: Sever
    camp: syntactic
    relation: "Both front a single AST with two surface forms, one dense for the model and one legible for people. Sever's legible side is SIRS JSON, a format of its own; SimPy's legible side is ordinary Python, so the human reader has nothing new to learn."
  - slug: quasar
    name: Quasar
    camp: orchestration
    relation: "Both keep Python as the familiar surface and change what sits on the other side of it. Quasar has models write a Python subset and transpiles it into a language with parallelism and reliability guarantees; SimPy has models write a denser grammar and transpiles it back into ordinary Python."
history:
  - when: "Apr 2024"
    what: "arXiv preprint v1, \"AI Coders Are Among Us: Rethinking Programming Language Grammar Towards Efficient Code Generation\"."
  - when: "Aug 2024"
    what: "arXiv v2; research artefact repository published with the tree-sitter grammar, the SimPy/Python converter and the experiment scripts."
  - when: "Sep 2024"
    what: "Published in the proceedings of ISSTA '24 (ACM SIGSOFT International Symposium on Software Testing and Analysis), Vienna."
  - when: "Dec 2025"
    what: "The same group publishes Token Sugar (arXiv 2512.08266, ASE '25), which mines reversible shorthand for frequent code patterns and describes itself as complementary to prior grammar-simplification work such as SimPy."
---

## The thesis.

The paper opens from an observation about audiences. Programming languages, it argues, were designed for two readers, the machine that executes the program and the human who writes and maintains it, and Python in particular follows the principle that "readability counts." Large language models now form a third audience, and every indentation run, newline, colon and parenthesis that helps a human reader costs a model a token to read or generate. The authors call the alternative *AI-oriented grammar*: a grammar that keeps only the notation needed to fix the structure of a program and discards anything that exists for visual comprehension.

<p class="pullquote">Code written with AI-oriented grammar discards formats and uses a minimum number of tokens to convey code semantics effectively.</p>

SimPy is the paper's proof of concept, produced by revising the Python grammar rule by rule. Its distinctive move is to change the surface without changing the language underneath: a SimPy program parses to exactly the AST its Python counterpart produces, which means a deterministic converter can translate in both directions. The paper's DualCode framework uses that property so that a model reads and writes SimPy while human developers continue to see Python, and the authors state that the conversion adds negligible latency (under 1.0 ms for code under 500 tokens).

## What it looks like.

<div class="code-sample">
  <div class="code">
<pre><span class="kw">def</span> two_sum(nums: <span class="ty">list</span>[<span class="ty">int</span>], target: <span class="ty">int</span>) -&gt; <span class="ty">list</span>[<span class="ty">int</span>]:
    chk_map: <span class="ty">dict</span>[<span class="ty">int</span>, <span class="ty">int</span>] = {}
    <span class="kw">for</span> index, val <span class="kw">in</span> enumerate(nums):
        compl = target - val
        <span class="kw">if</span> compl <span class="kw">in</span> chk_map:
            <span class="kw">return</span> [chk_map[compl], index]
        chk_map[val] = index
    <span class="kw">return</span> []
<!-- -->
<span class="kw">&lt;def_stmt&gt;</span>two_sum nums:<span class="ty">list</span>[<span class="ty">int</span>] target:<span class="ty">int</span><span class="op">&lt;arrow&gt;</span><span class="ty">list</span>
[<span class="ty">int</span>]<span class="ct">&lt;block_start&gt;</span>chk_map:<span class="ty">dict</span>[<span class="ty">int</span> <span class="ty">int</span>]={}<span class="kw">&lt;for_stmt&gt;</span>
index,val enumerate(nums)<span class="ct">&lt;block_start&gt;</span>compl=target-val
<span class="kw">&lt;if_stmt&gt;</span>compl<span class="op">&lt;in&gt;</span>chk_map<span class="ct">&lt;block_start&gt;</span><span class="kw">&lt;return&gt;</span>[chk_map
[compl] index]<span class="ct">&lt;block_end&gt;</span>chk_map[val]=index<span class="ct">&lt;block_end&gt;</span>
<span class="kw">&lt;return&gt;</span>[]<span class="ct">&lt;block_end&gt;</span></pre>
  </div>
  <p class="caption">The paper's Figure 3: the same function in Python and in SimPy, which share an AST and execution results. The paper counts 72 GPT-4 tokens for the Python and 60 for SimPy. SimPy itself contains no newlines; the line breaks in the lower half follow the figure's wrapping, and structure is carried by <code>&lt;block_start&gt;</code> and <code>&lt;block_end&gt;</code>.</p>
</div>

## Distinctive moves.

- **Placeholders as vocabulary entries.** Keywords, operators and layout become tokens such as `<def_stmt>`, `<if_stmt>`, `<arrow>`, `<in>` and `<line_sep>`, each added to the tokeniser vocabulary so it costs exactly one token. The paper describes this as replacing constant terminals with distinct placeholders.
- **Delimiters removed where the grammar does not need them.** Parameter parentheses and the trailing colon on compound statements are dropped when a following construct already marks the boundary, and some separating commas become spaces (`dict[int int]` in the sample). The paper gives a proof for `if_stmt` that the rewritten rule stays unambiguous.
- **Indentation replaced by explicit block tokens.** `NEWLINE INDENT … DEDENT` becomes `<block_start> … <block_end>`, so whitespace carries no meaning and formatting tokens disappear from the generated stream.
- **Same AST, two audiences.** Because SimPy round-trips through the Python AST, the grammar never asks a human to read it. The paper concedes the corollary: on its own, SimPy fits only scenarios where people do not see the generated code, which DualCode exists to work around.

## Maturity.

SimPy is a research artefact rather than a maintained language. The paper was posted to arXiv in April 2024 and accepted at ISSTA '24. The accompanying repository, published in August 2024, contains the tree-sitter grammar, the SimPy/Python converter and the training and evaluation scripts, and has had no further development since a README update in October 2024. No licence file accompanies the code.

The paper reports token reductions of between 8.6% and 34.7% across the tokenisers it measured, including 13.5% with CodeLlama's tokeniser and 10.4% with GPT-4's. It trains CodeGen-NL, TinyLlama and Pythia either directly on SimPy or on Python and then SimPy, and reports that the models maintain or improve their performance; one example it gives is a CodeGen model rising from 7.32% to 9.15% Pass@10 on HumanEval after further training on SimPy. The approach depends on training: an off-the-shelf model has never seen the placeholder tokens, so the gains require fine-tuning or pretraining with an extended vocabulary.

## Agent tooling.

None in the sense the catalogue usually means. There is no agent guide, skill file or MCP server; the converter in the repository serves the paper's DualCode workflow, translating model output into Python for people and test harnesses.

SYSTEM PROMPT (ADDENDUM): Transcript → Engineering Knowledge Base — AI / ML topics

This is a COMPANION to `transcript-to-knowledge-base.md` (base) and `transcript-to-knowledge-base-DEV-INFRA.md`.
Read the base spec FIRST — all wrapper sections still apply (Executive Summary, Learning Objectives,
Prerequisites, Big Picture, Concept Dependency Graph, Mental Models, Common Beginner Confusions, Common
Mistakes, Interview Questions, LIVE LECTURE Q&A, Mental Models, Action Items, Revision Guide, One-Page
Cheat Sheet, 80/20 Analysis, sticky `<nav class="toc">`, footer). The DEV-INFRA "CONCEPT & EXPLANATION
STANDARD" (per major concept: beginner definition / why it exists / ≥2 analogies / real example /
internal mechanics / diagram / code / advantages-limitations-tradeoffs) ALSO applies — these lectures
are concept-centric.

Topics in this track: neural networks, transformers, attention/self-attention, tokenization &
embeddings, positional embeddings, tensors & PyTorch, autograd/backprop, training models, RAG,
fine-tuning, LLM APIs & agents, etc.

==================================================================================
WHAT'S DIFFERENT FOR AI/ML (vs the dev/infra track)
==================================================================================
1. **Code language = Python (PyTorch / numpy / the OpenAI or relevant SDK)** — match the lecture's stack,
   NOT Node/YAML. Show real, idiomatic, complete Python. Still HTML-ESCAPE everything inside
   `<code>`/`<pre>` (`<`→`&lt;`, `>`→`&gt;`, `&`→`&amp;`; e.g. `x: list[int]`, `Tensor[B, T, C]`,
   `if x &lt; 0`, `a &amp; b`). NO runtime verification (no Python/torch/GPU on the build box) — write
   correct, faithful code, sanity-check by eye, and note in the Executive Summary that snippets are
   illustrative and not executed.
2. **Math matters — render it readably.** Show the key formulas (e.g. attention =
   softmax(QKᵀ/√dₖ)·V) in a clear `<pre class="art">` block or inline with proper notation, and ALWAYS
   walk through them in plain English term-by-term + a tiny numeric worked example (e.g. a 2×2 attention
   on toy vectors). Use Unicode math symbols (×, ·, √, Σ, ², ₖ, ⁻¹, →, ∂) rather than LaTeX (no MathJax
   in the page). Explain dimensions/shapes explicitly (batch B, sequence T, channels/dim C, heads H).
3. **Diagrams: Mermaid + UML, plus tensor-shape / architecture ASCII.** Mermaid flowcharts for model
   architecture (token → embedding → +positional → [self-attention → MLP]×N → output) and data flow;
   Mermaid sequenceDiagram for agent loops / training steps; a PlantUML companion where a formal diagram
   helps. Use ASCII `<pre class="art">` for tensor-shape walkthroughs and matrix layouts. Same Mermaid
   rules as always (quote EVERY node label `A["text"]`, escape `&lt;`/`&gt;`/`&amp;` inside, `<br/>`
   breaks, dotted `A -. "text" .-> B`, keep the clipping fix in the head).
4. **Intuition before math.** Lead every concept with a plain-language analogy and the "why", THEN the
   formula/code. The audience is learners — attention as "each word looking at every other word and
   deciding how much to pay attention to it" before the matrix algebra.
5. **CODE & EXPLANATION STANDARD per major mechanism** (the AI/ML analog of the DSA 8-point rule):
   (a) beginner intuition + analogy; (b) the math/formula shown + explained term-by-term; (c) a tiny
   worked numeric/shape example (dry-run); (d) the PyTorch/Python implementation in a
   `<details><summary>…</summary>` with key-line comments; (e) a `<details><summary>Walkthrough</summary>
   <ol>…</ol></details>` explaining it line by line; (f) shapes/dimensions called out; (g) common
   pitfalls (shape mismatches, no softmax scaling, forgetting `.backward()`/`zero_grad()`, off-by-one in
   masking, etc.).

==================================================================================
DEPTH FLOOR — MANDATORY (same bar as the other tracks)
==================================================================================
≥8000 words / ~80KB+, matching `DSA-14-Recursion-and-Backtracking-Knowledge-Base.html` (~87KB):
per major concept ≥3 analogy-or-`.callout`s, ≥1 diagram, a worked example; ≥3 NAMED Mental Models;
≥4 numbered Common Mistakes (wrong→why→fix); ≥4 Beginner Confusions; Interview Questions tiered
Beginner/Intermediate/Advanced/System-Design (≥2 each — ML interview flavor: "explain attention",
"why scale by √dₖ", "vanishing gradients", etc.); LIVE LECTURE Q&A grouped by theme (≥5, real questions
cleaned); a 4-part Cheat Sheet (Key Concepts / Key Formulas / Key Code/APIs / Key Definitions); concrete
Action Items (a mini-notebook/experiment); 80/20 Analysis ranked. Gate on WORD COUNT, not just tags.

==================================================================================
THEME & MECHANICS (unchanged)
==================================================================================
THEME = GRAPHITE. Copy the ENTIRE `<head>` VERBATIM from `DSA-4-Basics-of-DSA-Knowledge-Base.html` in
ONE read (graphite palette + Mermaid clipping fix: `fontFamily: 'Arial, Helvetica, sans-serif'`,
`flowchart:{…}`, `.mermaid foreignObject{overflow:visible}`). Update only `<title>`. Do NOT revert
fontFamily to 'inherit'. Sticky `<nav class="toc">` linking every section; balanced tags; all nav
anchors resolve; build skeleton-FIRST then fill 2-3 sections per Edit; short final message.
ASR transcript hygiene: drop greetings/polls/admin/glitch-repeat-runs; "s" sometimes appears as a space;
re-derive the math/code (these are auto-transcribed — a mis-stated formula or number can slip through,
so state the CORRECT, standard ML formulation).

Net goal: a world-class, deeply detailed AI/ML knowledge base — intuition-first, math-explained,
PyTorch/Python code, diagrams, analogies, worked examples, interview prep, preserved live Q&A — that
teaches the topic better than the original lecture.

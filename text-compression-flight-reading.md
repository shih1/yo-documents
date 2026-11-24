# Text Compression for LLM Agents — Flight Reading

*A self-contained ~15-minute guide to how text compression / context filtering works in modern LLM systems, what the core papers actually proved, and how it maps directly to Illuminate.*

---

## 1. The Mental Model: Audio Compression & DSP Analogy

Your instinct is spot on: **what we are building is much closer to an audio *filter chain* than a zip file.**

If you think in audio engineering / DSP terms, the entire LLM text-compression literature snaps into focus immediately:

| Audio / DSP Equivalent | LLM Text Equivalent | What It Actually Does |
| :--- | :--- | :--- |
| **`FLAC` / `ALAC`** *(lossless codec)* | `gzip` / `zstd` | Shrinks storage, reconstructs 100% of samples on playback. **Useless for LLM context windows** because the model still has to "listen" to the full uncompressed stream. |
| **Noise Gate / Silence Trim** *(~0ms DSP)* | **Observation Masking** *(JetBrains, 2025)* | Mutes dead air, room hum, and mic bleed without touching the vocals. In coding agents, >80% of the "recording" is raw tool dumps—masking old tool outputs is a zero-latency noise gate. |
| **`MP3` / `AAC` / `Opus`** *(psychoacoustic coding)* | **Surprisal Pruning** *(Selective Context, LLMLingua-1)* | Uses a perceptual model to throw away frequencies the ear won't miss (auditory masking). Here, a small LM throws away *predictable* tokens—effective, but push the bitrate too low and you get ugly artifacts ("telegraph" text). |
| **Bandpass / Dynamic EQ** *(frequency-selective filter)* | **Sentence Classifiers** *(Provence, EXIT)* | **A true filter, not a codec.** You pass a target band (the query: *"ready for Godspeed?"*) and the filter cleanly cuts out-of-band sentences while letting in-band text pass through **100% raw and untouched**. |
| **Heavy Limiting / Re-recording a Cover** | **LLM Summarization** | Re-renders the entire track from scratch. Slow, squashes the transients (exact filenames, stack traces, constraints), and introduces coloration/hallucination. |

> [!IMPORTANT]
> **Why "Filter" > "Compression" for Illuminate:**
> A codec (`MP3`, `LLMLingua-1`) degrades *every* part of the signal to hit a bitrate. A **filter chain** (Noise Gate → Bandpass Filter) cuts out the garbage while keeping the actual signal **verbatim and uncolored**—which is huge when a small local model (`Clef-Flash`) is the listener.

Every method in the literature sits on two axes:

1. **Hard vs. Soft:**
   * **Hard (Text-domain):** Keeps actual readable text (tokens, lines, sentences). Works with *any* downstream model (Clef-Flash, Claude, Gemini, Qwen).
   * **Soft (Latent/KV-cache):** Squashes text into dense model-specific vectors. Locked to one model's weights—we can ignore this for Illuminate.
2. **The Four Families:**

```mermaid
flowchart TD
    RAW["Raw Transcript / Context"] --> A["1. Noise Gate: Structural Masking<br/>(Observation Masking · ~0ms)"]
    RAW --> B["2. Psychoacoustic Codec: Surprisal<br/>(Selective Context · LLMLingua-1)"]
    RAW --> C["3. Bandpass / Dynamic EQ: Classifier<br/>(LLMLingua-2 · EXIT · Provence)"]
    RAW --> D["4. Re-render: Abstractive Summary<br/>(LLM Rewrite · Slow & Lossy)"]
```

Let's walk through all four families—starting from the zero-latency noise gate and moving to the learned bandpass filters.

---

## 2. Family 1 — Coding-Agent Structural Filters (Observation Masking)

Before reaching for neural networks, researchers asked a blunt question about coding agents: **where do all the tokens actually go?**

### Key Paper: *The Complexity Trap* (Lindenbauer et al., JetBrains Research, 2025)
* **arXiv:** `2508.21433` — *Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management*
* **The empirical finding:** Across SWE-agent and OpenHands trajectories, **>80% of all tokens are raw tool outputs** (`read_file`, `grep`, test logs, terminal stdout). User prompts and agent reasoning are a tiny fraction.
* **The method (Observation Masking):**
  * Keep every **user prompt** and **agent reasoning / action** verbatim.
  * Keep the most recent $K$ tool outputs intact (the active working set).
  * Replace older tool outputs with a 1-line placeholder stub:
    ```text
    [Observation masked: read_file backend/internal/agents/scorer.go (459 lines)]
    ```
* **The surprise result:** Simple observation masking cut token costs roughly **in half** and **matched or beat expensive LLM-based summarization** on solve rate. Why? Because LLM summarizers accidentally smooth over exact filenames, error codes, and edge cases—while masking keeps the exact reasoning chain and recent evidence untouched.

### Companion Paper: *Contextual Memory Virtualisation* (Santoni et al., 2026)
* **arXiv:** `2602.22402` — *DAG-Based State Management and Structurally Lossless Trimming for LLM Agents*
* **The idea:** Treat agent history like OS virtual memory. Deterministically strip "mechanical bloat" (raw JSONL wrappers, base64 payloads, redundant metadata, repeated file reads) while keeping conversational turns untouched. Achieves up to **86% token reduction** with zero extra model calls.

### Where Structural Filtering Stops Working
Structural masking is near-magic for **tool bloat**, but it cannot help when the **non-tool text itself** is huge:
* A user pastes a 4,000-token design doc or error log into their prompt.
* A 40-turn back-and-forth conversation accumulates 10,000 tokens of prose.
* You need to decide *which lines* inside a single giant stack trace or file actually matter.

That's where **learned neural filters** come in.

---

## 3. Family 2 — Information-Theoretic Filtering (Surprisal / Perplexity)

The first wave of neural text filters came directly from Claude Shannon's information theory.

### Core Intuition: Self-Information (Surprisal)
Given a small causal language model (like GPT-2 or a 1.5B model), every token $x_t$ has a probability given the preceding tokens $x_{<t}$. Its **self-information** (surprisal) is:

$$I(x_t) = -\log_2 P(x_t \mid x_{<t})$$

* **Low surprisal (predictable):** Boilerplate, filler words, repeated headers, standard syntax (`"In order to make sure that we..."`, `"INFO 2026-11-23 ..."`). The small LM predicts these with high probability → **drop them**.
* **High surprisal (informative):** Error codes, variable names, constraints, sudden topic shifts, numbers (`"HTTP 503"`, `"scorer.go:284"`, `"do NOT add fallback"`). The small LM is surprised by these → **keep them**.

### Key Papers
1. **Selective Context** *(Li et al., EMNLP 2023)* — Computes self-information per lexical unit (token/phrase/sentence) with a small LM and drops the lowest-surprisal units until a target budget is met.
2. **LLMLingua** *(Jiang et al., Microsoft Research, EMNLP 2023 — `arXiv:2310.05736`)* — Improves on Selective Context with three tricks:
   * **Budget controller:** Don't compress everything equally—protect instructions/questions more than examples/context.
   * **Iterative token pruning:** Re-score chunks conditioning on *already-kept* tokens so you don't accidentally drop two complementary words together.
   * **Distribution alignment:** Lightly fine-tune the small compressor so its notion of "surprising" matches the larger target LLM.
   * **Result:** Up to **20× compression** on verbose prompts with minimal accuracy loss.

### The 2 Failure Modes of Surprisal Pruning
1. **Unidirectional blindness:** A causal LM reads strictly left-to-right. When scoring a word in Turn 1, it *cannot see* the user's final question at the end of the prompt. (Later fixed partially by *LongLLMLingua*, which prepends the question, at extra compute cost.)
2. **Choppy "telegraph" output:** Token-level pruning deletes articles, prepositions, and punctuation, turning text into garbled fragments like `"Agent repo scorer.go cap 8192 HTTP 400"`. Huge frontier models can still parse this; **small local models (1.5B–4B) often struggle with broken syntax.**

---

## 4. Family 3 — Learned Binary Classifiers (The Modern Sweet Spot)

Instead of using a causal LM's perplexity as a proxy for importance, the next wave of papers framed text filtering directly as **supervised binary classification**:

> For every token (or sentence) $i$, a tiny bidirectional encoder predicts $P(\text{keep}_i \mid \text{entire text}) \in [0, 1]$.

Because it's a **bidirectional encoder** (BERT / RoBERTa / DeBERTa style) doing a **single forward pass**, it:
* Sees the **whole context** (both before and after) when deciding what to keep.
* Runs in **tens of milliseconds** (no autoregressive decoding, no iterative passes).

### 1. Token-Level: *LLMLingua-2* (Pan et al., ACL 2024 — `arXiv:2403.12968`)
* **How it's trained (Data Distillation):** Ask GPT-4 to compress thousands of texts *strictly by deleting words* (no rewriting, no hallucinating). Label every original token `1` (kept) or `0` (dropped). Train a tiny **XLM-RoBERTa** token classifier on those labels.
* **Pros:** 3–6× faster than LLMLingua-1, task-agnostic, faithful (cannot invent words because it only deletes).
* **Cons:** Still token-level—at aggressive compression ratios (>3×), it produces choppy, ungrammatical text.

### 2. Sentence-Level: *EXIT* (Hwang et al., 2024 — `arXiv:2412.12559`) & *Provence* (Chirkova et al., ICLR 2025 — `arXiv:2501.16214`)
* **The shift:** Instead of dropping individual words, score and drop **entire sentences (or lines)**.
* **How Provence works:**
  * Uses a lightweight **DeBERTa** cross-encoder (~180M params) that takes `(query, context)` together.
  * Outputs a relevance score per sentence in a single forward pass and dynamically prunes sentences below a threshold.
  * **Key benefit:** Every kept sentence is **100% grammatically intact and verbatim**. Small downstream models (like Clef-Flash) read it cleanly without syntax shock.
  * **Query-aware:** You can pass `"Is this context ready for Godspeed autonomous execution?"` as the query, so Provence naturally keeps goals, plans, constraints, and unresolved errors while dropping chit-chat and irrelevant logs.

---

## 5. Family 4 — Abstractive Summarization (Why We Usually Avoid It)

Rolling LLM summarization asks another LLM to *rewrite* the history into a shorter summary.

| Why it's tempting | Why it bites you in practice |
| :--- | :--- |
| Produces clean, human-readable prose | **Latency:** Autoregressive decoding (generating 300 tokens takes seconds—often slower than just running System 1!) |
| Can synthesize across turns | **Hallucination / drift:** Summarizers soften hard failures (*"encountered minor build issues"*) and drop exact file paths/constraints |
| Good for human handoff notes | **JetBrains' Complexity Trap finding:** Costs more and performs *worse or equal* to simple observation masking |

---

## 6. Cheat Sheet: Comparing All Approaches

| Approach | Example Paper | Latency | Granularity | Strengths | Main Weakness |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Observation Masking** | *The Complexity Trap* (2025) | **~0 ms** (Go) | Tool outputs | Kills 80%+ of coding-agent bloat; zero extra model; lossless reasoning | Doesn't shrink giant user prompts or long prose |
| **Surprisal Pruning** | *LLMLingua* (2023) | Medium | Token | Unsupervised; works out-of-the-box with any small LM | Left-to-right blind; choppy syntax |
| **Token Classifier** | *LLMLingua-2* (2024) | **~20–50 ms** | Token | Fast, bidirectional, task-agnostic, zero hallucination | Choppy syntax at high compression |
| **Sentence Classifier** | *Provence* (2025) / *EXIT* (2024) | **~30–80 ms** | Sentence / line | Fast, bidirectional, **query-aware**, intact grammar | Needs a tiny local encoder (~180M) |
| **LLM Summarization** | Rolling compaction | **1–5 s** | Free-form | Best human readability | Slow, expensive, loses exact details |

---

## 7. Mapping This to Illuminate

For Illuminate, our downstream consumer is **System 1 (`Clef-Flash`)**, which has:
* A hard batch limit (`-ub 8192` tokens) and a latency sweet spot around **1.5k–4k tokens**.
* One fixed question: *"Is this context ready for Godspeed?"*

That makes a **2-stage extractive filter** a near-perfect fit:

```mermaid
flowchart LR
    T["Raw JSONL Transcript<br/>(20k–100k tokens)"] --> P1["Stage 1: Structural Filter<br/>(Observation Masking · Go · ~0ms)<br/>Keep user + assistant verbatim;<br/>mask old tool outputs"]
    P1 -->|"<= 3.5k tokens<br/>(80-90% of turns)"| S1["System 1<br/>(Clef-Flash)"]
    P1 -->|"> 3.5k tokens<br/>(overflow only)"| P2["Stage 2: Neural Filter<br/>(Provence-style sentence pruner · ~50ms)<br/>Query-aware line/sentence drop"]
    P2 --> S1
```

**Why this combo works so well:**
1. **Stage 1 does the heavy lifting for free:** Just like JetBrains' *Complexity Trap*, masking old tool outputs removes 80%+ of coding-agent bloat in <1ms with zero extra models.
2. **Stage 2 solves the long-tail overflow cleanly:** When a user pastes a massive spec, stack trace, or 50-turn thread, a sentence-level pruner (Provence/EXIT style) trims irrelevant lines *conditioned on the Godspeed readiness question*, keeping intact verbatim sentences instead of garbled tokens.
3. **Zero hallucination:** Both stages are strictly **extractive**—nothing is ever rewritten or invented.

---

## 8. Flight Reflection Questions (To Decide When You Land)

While reading, three quick design questions worth mulling over:

1. **Sentence vs. Token:** Does keeping intact lines/sentences (*Provence* style) feel strictly better than token pruning (*LLMLingua-2*) for code & transcripts? *(Hint: almost certainly yes for code and error traces.)*
2. **Always-on vs. Overflow-only:** Should Stage 2 only wake up when Stage 1 exceeds ~3.5k tokens, or do we ever want it filtering *noisy* short transcripts too?
3. **Single-purpose vs. Reusable:** Should this 2-stage filter live strictly inside Illuminate's System 1 pipeline, or also expose a clean `illuminate filter` CLI / HTTP endpoint that any coding agent can use?

---

## 9. Optional: Top 3 PDFs to Download Before Boarding

If you want to skim the originals offline on the plane, download these three in order:

1. **Must-read (most practical for coding agents):** *The Complexity Trap* — `https://arxiv.org/pdf/2508.21433`
2. **Must-read (best modern neural text filter):** *Provence* — `https://arxiv.org/pdf/2501.16214`
3. **Classic foundation (fast token classification):** *LLMLingua-2* — `https://arxiv.org/pdf/2403.12968`

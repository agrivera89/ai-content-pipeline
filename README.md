# Multi-agent content pipeline: search results → research → article

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)]
(https://colab.research.google.com/github/agrivera89/ai-content-pipeline/blob/main/content_pipeline.ipynb)

A Google Colab notebook that turns one search query (for example `speakeasy melbourne`) into a researched, publish-ready article in your publication's voice. It looks at what already ranks on Google, works out what the sources agree on, what only one source covers and what's off-topic, then plans, writes, edits and packages the article. **A human approves the plan before anything is written.**

Built with [LangGraph](https://github.com/langchain-ai/langgraph) (workflow), the OpenAI API (models), [SerpAPI](https://serpapi.com) (Google results) and [trafilatura](https://github.com/adbar/trafilatura) (page extraction). [LangSmith](https://smith.langchain.com) tracing is optional.

---

## How it works

```mermaid
flowchart TD
    B[Brief: query, angle, questions to answer] --> S
    S["① Scout<br/>Google results via SerpAPI + scrape each page"] --> R
    R["② Researcher<br/>notes per source → merge → score overlap, uniqueness and relevance"] --> T
    T["③ Strategist<br/>picks the format and drafts the outline"] --> H
    H{"✋ You<br/>approve or change the outline"} -->|changes| T
    H -->|ok| C
    C["④ Copywriter<br/>writes in your voice, only from the research"] --> E
    E["⑤ Editor<br/>fact grounding, voice, originality, SEO basics"] -->|revise, max 2 rounds| C
    E --> P["⑥ Publisher<br/>title tag, meta description, slug, FAQ schema, sources"]
    P --> O[(Files in Google Drive)]
```

| Step | What it does |
|---|---|
| **① Scout** | Fetches the top Google results (organic or the News tab) and People Also Ask questions, then downloads and cleans each page. Respects `robots.txt`, skips social sites, caps pages per domain. No AI here, just code. |
| **② Researcher** | One analyst call per source extracts topics and facts in parallel. A lead researcher merges them and scores each topic: **core** (covered by many sources: readers expect it), **differentiator** (covered by one source but highly relevant: your edge), or **excluded** (off-brief or against the editorial profile, e.g. crime news that happens to mention a bar). |
| **③ Strategist** | Chooses the best format for the search intent (curated list, area guide, itinerary, explainer) and builds an outline that answers every question in the brief. |
| **✋ Human checkpoint** | The run pauses and shows the outline. Type `ok` to approve, or describe the changes you want and it redraws the outline. |
| **④ Copywriter** | Writes the article from the approved outline and the research pack, in the voice learned from your example articles. Never invents names, prices, addresses or opening hours; uncertain details are marked `[VERIFY: …]`. |
| **⑤ Editor** | Checks unsupported claims, coverage of the brief's questions, word count, keyword placement and copied text (any 10-word run lifted from a source), and sends the draft back for up to 2 revisions. |
| **⑥ Publisher** | Produces the SEO package: title tag, meta description, slug, FAQ schema (JSON-LD) and the list of sources used. |

## What you get

Each run writes a folder to `MyDrive/content_pipeline/runs/<run-id>/`:

| File | Contents |
|---|---|
| `final.md` | The finished article |
| `seo.json`, `faq_schema.json` | SEO metadata and FAQ schema |
| `research_report.md` | Every topic found, how many sources covered it, what was dropped and why |
| `outline.md` | The approved outline |
| `sources.md`, `sources_index.json` | The pages that were used |
| drafts and reviews | Every draft and every editor review, for transparency |

## Quick start

1. **Get API keys**
   - [OpenAI](https://platform.openai.com/api-keys): `OPENAI_API_KEY`
   - [SerpAPI](https://serpapi.com/manage-api-key): `SERPAPI_API_KEY`
   - Optional, [LangSmith](https://smith.langchain.com): `LANGSMITH_API_KEY` for tracing every step
2. **Open the notebook in Colab** with the badge above.
3. **Add the keys** under **🔑 Secrets** in Colab's left sidebar, and turn on notebook access for each one. Never paste keys into the notebook itself.
4. **Edit the config cells** (once):
   - **Settings**: models, search market (country, Google domain), how many sources
   - **Editorial profile**: what's in and out of scope for your publication. This is what the Researcher filters against.
   - **Voice**: paste 3–6 of your best articles, or put them in `MyDrive/content_pipeline/voice_examples/`
   - **Briefs**: one per article. Three examples are included (`speakeasy`, `vietnamese`, `tekapo`).
5. **Runtime → Run all.** The run pauses at the outline: type `ok` or your changes.

## Configuration tips

- **Search mode:** `"organic"` for guides and evergreen topics, `"news"` for the Google News tab. Set per brief with `search_mode`.
- **Framing queries** in each brief are the questions the article must answer. The Editor checks every one.
- **`author_notes`** lets you add your own first-hand tips. They're treated as trusted facts and woven into the article.
- **`extra_urls`** forces specific pages into the research, useful when Google results are thin.
- **Batch mode:** set `HUMAN_REVIEW = False` and loop over `start_run(brief)` to run several briefs without stopping.
- **Recovering a run:** progress is checkpointed to Drive. If Colab disconnects, `resume(run_config("<run-id>"))` continues from the last completed step.

## Cost

Each article uses a handful of SerpAPI searches (1 credit per results page) and a few dozen model calls. The run prints an estimated model cost at the end; update `PRICES_PER_MTOK` in the notebook to match current OpenAI pricing.

## Responsible use

- The pipeline uses other sites' content as **research**, not as text to reuse. The Editor flags copied passages, and the Copywriter rewrites from extracted facts.
- Always have a person fact-check the article before publishing, especially anything marked `[VERIFY: …]`, prices and opening hours.
- Respect each website's terms of use. The scraper honours `robots.txt` and identifies blocked pages rather than working around them.

## Repository contents

```
content_pipeline.ipynb   the notebook (everything runs in Colab)
README.md                this file
```

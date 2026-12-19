<p align="center">
  <img src="images/raggit-logo.png" alt="raggit" width="380">
</p>

<p align="center">
  <b>Offline document search and AI answers for small businesses and academies.</b><br>
  <a href="https://raggit-site.vercel.app"><b>Live demo</b></a> · design notes, measurements and lessons learned
</p>

---

> **About this repository.** raggit is a product I am designing and building alone. The source code is private;
> this repository explains how it works, why it is built this way, and what was measured — so the technical
> decisions can be checked without the code. Everything here is from the real project, and planned work is marked as planned.
>
> 한국어 요약: 작은 회사·학원의 공유 폴더 문서와 DB를 그대로 읽어, 고객 홈페이지에서 ⌘K 한 번으로 검색하고
> 근거가 달린 AI 답변을 받는 **오프라인 RAG 솔루션**입니다. 제품 코드는 비공개이고, 이 저장소에는 설계 결정·실측 결과·
> 문제 해결 기록을 정리했습니다. 직접 써 보려면 [라이브 데모](https://raggit-site.vercel.app)를 열어 주세요.

<p align="center">
  <img src="images/2-typing.jpg" alt="Results appear while typing" width="32%">
  <img src="images/4-ask.jpg" alt="AI answer with citations" width="32%">
  <img src="images/5-admin.jpg" alt="Admin page with folder and DB sources" width="32%">
</p>

## The problem

Companies of 5–50 people and private academies have plenty of internal knowledge — rules, manuals, notices, FAQs —
but no IT staff, no budget for cloud AI contracts, and often a wish to keep documents in the office.
raggit is designed for **one CPU-only mini PC with 24 GB RAM** in the customer's office. It reads the folders and
database tables the customer already has, and gives staff a Korean search box with AI answers that cite their sources.
Nothing is uploaded and no data leaves the building.

## Try it

**https://raggit-site.vercel.app** is a fictional academy homepage with raggit attached by one script line.
Press **⌘K** / **Ctrl+K**, type `수강료 환불` or `테스트`, then **Shift+Enter** to ask the AI.
The server behind it is a free Oracle Cloud ARM instance (2 cores, 12 GB, no GPU) published through a Cloudflare Tunnel, running gemma3 4B: search is instant, AI answers take 30–60 s (about 90 s when the model is cold). If the server is unreachable, the page switches to a screenshot tour by itself.
All documents and rows are fictional.

## Architecture

```mermaid
flowchart LR
  subgraph Office[Customer office · offline]
    subgraph PC[raggit mini PC · 24 GB · no GPU]
      APP[app<br/>FastAPI · worker]
      DB[(SQLite<br/>FTS5 + sqlite-vec)]
      OL[ollama<br/>bge-m3 · qwen2.5 7B]
      APP --> DB
      APP --> OL
    end
    NAS[/Shared folder · NAS<br/>read-only mount/] --> APP
    CDB[(Customer DB<br/>SELECT-only account)] --> APP
    WEB[Customer pages<br/>widget.js or JSON API] -->|search · ask| APP
  end
```

**Indexing**: changed files (size + mtime) and changed DB rows (fingerprint) are queued → text extracted with page
numbers → 500-character chunks with 100 overlap → Kiwi morphemes into FTS5 and bge-m3 vectors (1024-d) into sqlite-vec,
in batches of 32.

**Searching and answering**:

```mermaid
flowchart LR
  T[typing] -->|60 ms| K[keywords + synonyms<br/>tens of ms]
  P[pause] -->|350 ms| H[keywords + vectors<br/>RRF · ~0.1 s]
  A[Shift+Enter] --> G{relevant?}
  G -- no --> N[not found<br/>LLM skipped]
  G -- yes --> C[3 distinct chunks] --> L[qwen2.5 7B<br/>streams answer + citations]
```

Stack: Python 3.12, FastAPI, Jinja2 + plain JS (no frontend build), SQLite (FTS5, sqlite-vec), Kiwi, Ollama,
Docker Compose, Cloudflare Tunnel, Vercel for the demo site.

## Design decisions

| Decision | Why | Trade-off accepted |
|---|---|---|
| **Two containers, SQLite for everything** | A 10-person office has no one to run Postgres, Elasticsearch and a vector DB. Keyword index, vectors and metadata live in one file, so backup and restore are copying one `data/` folder. | SQLite allows one writer at a time; only the background worker writes, which is fine for tens of users. |
| **CPU only, 24 GB, 7B model** | Mini PCs without GPUs are what these customers buy. A 3B model was 2× faster but dropped half of a refund rule in its answer, so 7B (4-bit, ~5 GB) is the default. | Answers on CPU take seconds, not milliseconds, so they stream and are generated only on request. |
| **Read sources, never upload** | Uploaded copies go stale the day someone edits the original. raggit mounts folders read-only and reads DB tables with SELECT-only accounts; an unplugged NAS never wipes the index. | DB sources are capped at 100,000 rows: on CPU, indexing time is the limit, not memory. |
| **Search box inside the customer's pages** | Staff search where they already work. One `<script>` tag draws a Spotlight-style box in a shadow DOM; JSON APIs let customers build their own UI instead. | Works only where the browser can reach the box (office network), which is intended. |
| **Typing never waits for a model** | Keyword search runs on every keystroke with no model call; vectors are added when typing pauses; the LLM runs only when asked. Older responses are dropped so results never flicker backwards. | Two requests per search instead of one. |
| **Access by network and accounts, not by `Origin`** | `Origin` headers and widget options are chosen by the caller. They may narrow results but never widen them. Behind Docker Desktop or a tunnel every client shares one IP, so admin pages always need an account (scrypt, HttpOnly sessions, lockout after 5 failures). | Admins must sign in even on the office network. |
| **One AI answer at a time** | A CPU running two generations makes both slow. Other askers get HTTP 429 with `Retry-After`, and indexing pauses while an answer is generated. | Users may wait for their turn. |

## Measured, not guessed

Development machine: Apple Silicon Mac, Docker limited to 10 vCPU / 11.6 GB. These are development measurements,
not a guarantee for a customer's 24 GB x86 mini PC. Single request and warm models unless noted.

| What | Result |
|---|---|
| Index size | ~5 KB per chunk — 100,000 DB rows ≈ 0.5 GB |
| Vector search, 100,000 chunks | 0.18 s (p50) |
| Hybrid search, demo data | ~0.1 s; a repeated query 13–14 ms with the query-vector cache |
| Models in memory | 7.3 GB (bge-m3 + qwen2.5 7B) — the models, not the rows, size the machine |
| Indexing speed (the bottleneck) | ~9 short DB rows/s, ~3 document chunks/s |
| AI answer, CPU only | 46 s → 16–31 s after cutting the prompt to 3 distinct chunks |
| AI answer, same 4 questions | CPU: 16.3 s to first token, 20.2 s total · Apple M5 GPU: 2.4 s / 3.6 s |
| 30 simultaneous keyword searches | all HTTP 200, p50 412 ms, p95 620 ms |
| 1 AI answer + 29 keyword searches | all HTTP 200, searches p50 309 ms — searching is not blocked by an answer |
| 30 simultaneous AI requests | 1 answered, 29 rejected fast with 429 + `Retry-After` |
| Retrieval regression set | 36/36 (keyword, synonym, multi-term, no-result, group, paraphrase) |
| Public demo server, Oracle Cloud ARM (Neoverse-N1, 2 cores, 12 GB) | Prompt reading 5.5 → 21 tokens/s (3B) by upgrading Ollama 0.6.8 → 0.40 · answers: qwen2.5 3B 15–35 s, gemma3 4B 30–65 s (demo), qwen2.5 7B 70–150 s |
| Automated tests | 121 pytest tests, no Ollama or MySQL needed (fake embedder and chat model) |

**What the numbers changed**
- **Profile before optimizing.** Answers took 46 s. Timing each phase showed the CPU spent most of it *reading* the
  prompt (31 tokens/s), not writing the answer. The fix was a shorter prompt — 3 distinct chunks of up to 800 characters
  instead of 5 chunks of up to 1,200 — not a smaller model.
- **More RAM does not make answers faster.** Reading the prompt is compute-bound, and writing each token reads the
  whole ~4.7 GB model, so speed follows compute and memory bandwidth. During the CPU run the containers used about
  3 GB of their 11.6 GB limit. The same model on a GPU answered about 5× faster — so the upgrade to offer is a GPU, not memory.
- **Check the runtime before shrinking the model.** On the cloud ARM demo server a 7B answer took about 5 minutes.
  Timing the model server directly showed prompt reading at 5.5 tokens/s even for 3B; the same weights on a newer Ollama
  read 21 tokens/s on the same 2 cores — 4× from a version change alone. Only then was the model size chosen for
  2 cores, which is half of what the product targets; the product default stays 7B.
- **A wrong answer is a test case, not a prompt tweak.** "결석하면 보강?" was answered "yes" although the source gives
  make-up classes only for teacher cancellations. I ran each fix against the real search context on the demo server:
  a case rule, quote-first, few-shot examples and near-duplicate removal all left qwen2.5 3B and 7B answering "yes".
  Since every prompt failed on both sizes, it was a model limit; gemma3 4B with two rules (decide which case the
  question is about; list every tier of a rule) answered all four check questions correctly. The closing rule also had
  to drop the word "concise", which made the 4B model cut the refund tiers. A regression test keeps the rules in place.
- **Rows don't size the machine, models do.** 100,000 rows add about 0.5 GB of index; the two models take 7.3 GB.

## Problems found along the way

| Symptom | Cause | Fix |
|---|---|---|
| qwen2.5 sometimes answered Korean questions in Chinese | Short Korean contexts; the language rule was far from the end of a long prompt | Repeat the language rule at the end of the prompt |
| First search after start-up took 0.75 s | Kiwi loaded lazily on first use | Warm up at start: 10 ms |
| Network rules would have treated the internet as the office | Docker Desktop shows every visitor as `192.168.65.1` | Admin pages always require a signed-in account |
| Public demo died for good after the laptop slept ("Tunnel not found") | Quick tunnels get a new random hostname | Named tunnel on a fixed hostname; the demo page detects outages and recovers within 30 s |
| Users still saw an old search box after a fix | Cloudflare rewrote `no-cache` to a 4-hour browser cache | Serve `widget.js` with `no-store` |
| Searching "선생" did not find "강사" | Missing synonyms | Audited 146 domain terms against the synonym groups: gaps 75 → 9; synonyms apply at query time, so no re-indexing |
| 7B answers took ~5 min on the cloud demo server | Ollama 0.6.8 read prompts at 5.5 tokens/s on ARM Neoverse-N1 | Server-only override to Ollama 0.40 (4× faster) and the 3B model for the 2-core demo |
| Demo went down whenever the laptop slept | The demo server was a MacBook | Moved to an Oracle Cloud Always Free ARM instance; a scripted deploy copies the code, index and settings |
| "결석하면 보강?" was answered "yes" | The source gives make-up classes for teacher cancellations and recordings for absences; qwen2.5 3B and 7B merged the two under every prompt tried | Two prompt rules (pick the case, list every tier) + gemma3 4B for the demo; regression test. Product default still under evaluation |
| A semantic-only result looked like a keyword hit | Vector search found related text without the typed word | Label such results "관련 자료" instead of highlighting |

## Operations and installation

| Item | Status |
|---|---|
| Offline install bundle for Linux and Windows (Docker), with checksums | Implemented; validated in network-isolated linux/amd64 containers |
| First admin, collection, search and answers in the installed package | Validated in containers |
| Restart, `SIGKILL` recovery, backup → restore → rollback, failed update → automatic restore | Validated in containers |
| Admin page: per-source collection, progress, synonyms, paging and search, document viewer | Implemented |
| Public demo on Oracle Cloud Always Free (ARM, 2 cores, 12 GB): scripted deploy, Cloudflare Tunnel, hourly cost guard that stops instances if any charge appears (instance principal, no stored keys on the server) | Running |
| Linux native and Windows native installers (no Docker), Kubernetes manifests | Planned |
| Validation on a real 24 GB x86 mini PC | Planned |

## How it was built

- Design decisions were written as ADRs, and capacity and latency were measured before choosing defaults.
- Built with AI coding agents (Claude Code and Codex) working in parallel in one repository; I set the product rules, reviewed changes, and verified results.

## Contact

Kyuheon Lee · [GitHub](https://github.com/KYUHEON-LEE-94) · the source code can be shown on request.

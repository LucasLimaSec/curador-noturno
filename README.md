# Curador Noturno (Night Curator) — infosec

> 🇧🇷 Full step-by-step deployment guide in Portuguese: [README.pt-BR.md](README.pt-BR.md)

A morning **information security digest delivered on Telegram**, produced
overnight by a language model. A small, always-on server orchestrates
everything and never loads a model itself: triage and summarization go to the
free tier of the **Gemini API**. Any Linux machine with Python 3.10+ and
internet access will do.

```
23:30  local: collect 21 sources                   seconds, no model
23:31  API:   triage   title + snippet -> score 0-10      ~100 items
23:45  local: dedup    same CVE / similar title           no model
23:45  API:   summary  only what passed and isn't a copy  ~15 items
07:00  local: build the digest and send it on Telegram
```

## The four design decisions behind the project

**1. Cascade.** Triage reads a short snippet and returns 20 tokens. The
expensive summary step only runs on what survived. This cuts ~70% of the
model's work.

**2. Model-free dedup, before summarizing.** The same vulnerability shows up
on BleepingComputer, The Hacker News and The Record: three different URLs,
three scores of 9, three digest slots. Grouping by shared CVE and title
similarity runs in milliseconds on the server and happens *before* the
summary, so every duplicate caught is also a summary call that doesn't spend
API quota.

**3. Schema-constrained output.** The triage JSON Schema is sent as
`responseJsonSchema`, and the API returns JSON that follows it: an integer
score from 0 to 10 and a short reason, with no surrounding text to clean up.

**4. A single rubric.** The whole scoring scale lives in
`config/perfil.yaml`. The prompt in `workers.py` defines no criteria at all
(see "Flaw 2" below for why that matters more than it seems).

Everything is resumable: state in SQLite, `INSERT OR IGNORE` keyed by URL
hash, retry with backoff and giving up after 3 attempts. If the API goes down
at 2 AM or the daily quota runs out, the remaining items stay queued
**without spending an attempt**, and the next night picks up where it left off.

## Quick start

```bash
git clone https://github.com/LucasLimaSec/curador-noturno.git ~/curador-noturno
cd ~/curador-noturno
sudo apt install python3-feedparser python3-yaml python3-requests   # or: python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env && chmod 600 .env            # GEMINI_API_KEY, TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID
python3 -m curador.cli init                         # create the database
python3 eval/teste_fumaca.py                       # smoke test, no key or internet needed -> "TUDO OK ✓"
```

The CLI commands, systemd units, calibration (`eval/avaliar.py`) and the
one-week audit are documented step by step in
[README.pt-BR.md](README.pt-BR.md). Code identifiers and CLI commands are in
Portuguese.

## Project layout

| Path | What it does |
|---|---|
| `curador/coletor.py` | Collects the RSS/Atom sources listed in `config/feeds.yaml` |
| `curador/workers.py` | Triage and summary workers (LLM calls) |
| `curador/llm.py` | Gemini API client: rate limiting, retries, structured output |
| `curador/dedup.py` | Model-free deduplication by CVE and title similarity |
| `curador/digest.py` | Builds and sends the morning digest |
| `curador/db.py` | SQLite state: the `itens` table is a queue with status |
| `curador/cli.py` | Command-line entry point |
| `config/perfil.yaml` | Reader profile and the 0-10 scoring rubric |
| `eval/` | Smoke test and evaluation scripts |
| `systemd/` | Timers and services for the nightly and morning runs |

## What changed in this version

Three relevance flaws were found by auditing the system against 34 real
security news items, and fixed.

**Flaw 1: duplicates filled the digest.** nginx's CVE-2026-4041 made it in
three times (BleepingComputer, The Hacker News, The Record), all scored 9. A
15-slot digest was delivering 11 topics. The only dedup was exact URL hash.
*Fix:* a dedicated `curador/dedup.py` stage between triage and summary that
groups by shared CVE and by Jaccard similarity over content words, also
comparing against what was delivered in the last 3 days. Duplicates are
**never summarized** and appear in the digest as "also on: ...".

**Flaw 2: two rubrics competing in the prompt.** The triage prompt appended
its own generic scale *after* the profile, the position with the most weight.
Since every source is already about security, that topical question pushed
everything up. *Fix:* the prompt defines no criteria; the full 0-10 scale
lives in `config/perfil.yaml`, and the smoke test fails if the generic rubric
comes back.

**Flaw 3: summarized items died without being delivered.** 19 items were
summarized and 15 delivered; four vanished, including a bug bounty writeup and
a container escape, both scored 9. Sorting was by score only, so ties broke
alphabetically by source. *Fix:* order by `score DESC, collected_at ASC`, a
cap of 4 items per source, leftovers announced in the footer ("3 queued for
tomorrow"), and items older than 72 h marked `expirado` (expired).

## About CISA

CISA retired its RSS feeds in May 2025; alerts and the KEV catalog now go out
only by email and social media. That's why there's no CISA feed here. KEV is
still available as JSON and would make a separate ~20-line collector.

## Roadmap

- **Model cascade:** triage on `gemini-3.1-flash-lite`, summary on a larger
  model, validated with `avaliar.py`.
- **Semantic dedup:** embeddings catch the same story told in completely
  different words, which Jaccard misses.
- **Shared queue:** `db.py` becomes a worker pool shared with other homelab
  automations.

## License

Distributed under the MIT License. See [LICENSE](LICENSE).

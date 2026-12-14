# fiscosemplice-distill

Knowledge base distilled from the Fisco Semplice YouTube channel
(affitti brevi / short-term rentals, Italian tax and compliance).
Only Fisco Semplice content lives here; MicioDev content lives in
`darkrei08/miciodev-distill`, and the processing code lives in
`darkrei08/media-distillation-toolkit`.

## Verified coverage (2026 scope)

- 82 complete transcripts from audio ASR: 32 long-form 2026 videos
  (31 live + 1 short) and 50 non-live 2026 shorts already downloaded.
- 5 long-form sources had sparse ASR (50-1034 words); targeted window
  retranscription raised them to 1623-4733 words with 0 low-density
  windows (whisper.cpp Vulkan, 2026-12-14).
- Catalog: 149 source IDs, 109 with distilled transcripts. The 27
  pre-2026 transcripts were archived privately and are excluded from
  active coverage; deleted 2025 media are not re-downloaded.

## Navigation

- `transcripts/INDEX.md` — every transcript by topic.
- `courses/affitti-brevi-fisco/knowledge/topics/` — distilled topic notes.
- `courses/affitti-brevi-fisco/knowledge/glossary.md`, `practices.md`.
- `docs/coverage-2026.md` — generated coverage counters and limits.
- `catalog/sources.json` — canonical source manifest.

## Evidence boundaries

- Transcripts are ASR output, `verification: pending` until human review.
- Coverage claims come from `media_distill/speech_coverage.py` (real
  segment intervals vs independent speech detection), never from the
  last timestamp alone. See `docs/coverage-2026.md`.
- See `NOTICE.md` for the publication policy for full transcripts.

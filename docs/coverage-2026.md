# Copertura 2026 — Fisco Semplice

Contatori generati dai manifest locali (catalog/sources.json + transcripts/).

- Catalogo: 149 ID sorgente; 109 distilled (32 long-form 2026 + 50 shorts 2026 + 27 pre-2026 distilled storici nel catalogo ma fuori ambito attivo).
- In ambito attivo 2026: 82 trascrizioni complete da audio ASR (32 long-form + 50 shorts).
- Pre-2026: 27 trascrizioni archiviate privatamente (/mnt/media-distillation/private-archive/fiscosemplice-pre2026-27), escluse dalla copertura attiva. Media 2025 eliminati non riscaricati.
- Ritrascrizione mirata 2026-12-14 su 5 sorgenti sparse: parole 161->3231, 87->4733, 50->3229, 877->3422, 1034->1623; finestre low-density residue: 0; coverage parlato 99.99/99.64/99.93/99.96/97.14%.
- Limite: silencedetect e euristica (musica forte puo' contare come parlato); le gap list sono in media_distill/speech_coverage.py.

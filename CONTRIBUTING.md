# Contributing and releases

Maintainers own merges, versions, tags and releases. Contributors never
publish releases or edit credentials. Knowledge changes land via PR to
`dev` and must keep `python3 scripts/validate-course-repo.py` green
(CI installs the pinned toolkit first; locally set `PYTHONPATH` to a
toolkit checkout). Transcripts are never committed; notes carry
provenance (video ID, timestamps, hashes) instead.

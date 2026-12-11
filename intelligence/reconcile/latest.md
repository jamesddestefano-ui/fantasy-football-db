# Mongo reconciliation — NEEDS_INGEST

ESPN 2026-12-11T04:19:51Z vs repository (newest import 2026-10-28T08:11:00Z). Transactions checked: 428.

## Completed on ESPN, not in the repository

- 2026-10-28T12:31:48Z FREEAGENT +Mason Taylor, -J.J. McCarthy
- 2026-10-28T12:32:32Z FREEAGENT +Geno Smith
- 2026-11-01T04:03:57Z FREEAGENT +Malik Willis, -Bam Knight
- 2026-11-04T08:59:02Z WAIVER +Greg Dulcich, -Geno Smith ($3)
- 2026-11-04T08:59:02Z WAIVER +Saints D/ST, -Commanders D/ST ($3)
- 2026-11-11T08:51:38Z WAIVER +Darren Waller, -Keaton Mitchell ($1)
- 2026-11-11T08:51:38Z WAIVER +Packers D/ST, -Saints D/ST ($3)
- 2026-11-11T08:51:38Z WAIVER +Fernando Mendoza, -Mason Taylor ($10)
- 2026-11-11T08:51:38Z WAIVER +Aaron Rodgers ($2)
- 2026-11-11T08:51:38Z WAIVER +Pat Freiermuth, -Kendre Miller ($1)
- 2026-11-12T02:12:39Z FREEAGENT +Roschon Johnson, -Darren Waller
- 2026-11-15T17:38:57Z FREEAGENT +Drew Lock, -Aaron Rodgers
- 2026-11-18T08:35:14Z WAIVER +Cam Ward, -Drew Lock ($3)
- 2026-11-18T08:35:14Z WAIVER +Austin Ekeler, -Roschon Johnson ($1)
- 2026-11-22T16:56:12Z FREEAGENT +Jets D/ST
- 2026-11-26T18:16:38Z FREEAGENT +Deshaun Watson, -Cam Ward
- 2026-12-10T23:20:31Z FREEAGENT +Tre Tucker
- 2026-12-10T23:22:19Z FREEAGENT +Panthers D/ST, -Packers D/ST

## Roster differences

- On ESPN, not in repo: Austin Ekeler, Fernando Mendoza, Jets D/ST, Panthers D/ST, Pat Freiermuth, Tre Tucker
- In repo, not on ESPN: Bam Knight, Commanders D/ST, J.J. McCarthy, Keaton Mitchell, Kendre Miller, Kyler Murray

FAAB: ESPN $27 · repository $54.0

Codex: ingest the drafts in intelligence/reconcile/pending/ (Mongo Live Check workflow).

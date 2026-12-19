# Mongo Brain — Week 15 Saturday injury update (2026-12-19 ~10:30 AM ET)

Tom Brady of Ass (JDD), 4-10, vs SHOWSTOPPERS (BE3, 4-10). ESPN on current slots (2026-12-19T11:11:08Z snapshot): **111.03 vs 135.92**. James is a big underdog, so close calls lean toward upside.
FAAB $27. Roster 16/16. **The Geno Smith claim failed.** ESPN shows Geno on "You're a JaGoff" (bench), and Panthers D/ST is still on James's roster.

**No new DECISION** (rule 011). `mongo-2026-w15-lineup-001` already named Darnold as the fallback if Geno wasn't claimed. Friday reports put no James starter on Q/D/O, so that lineup stands as recorded.

**ESPN still has the wrong lineup (as of 6:11 AM ET).** Mendoza is at QB, Tucker at FLEX and Panthers D/ST at D/ST, with Lamb, Darnold and Jets D/ST benched. **Darnold locks at 5:00 PM ET today (at PHI).** Fix the lineup before then:
- QB: Mendoza → **Darnold**
- FLEX: Tucker → **Lamb**
- D/ST: Panthers → **Jets**

## Starter check (Week 15 statuses, NFL.com game-by-game report, ~Dec 18)

| Slot | Player | Game (ET) | Status | ESPN proj |
|---|---|---|---|---|
| QB | Sam Darnold | SEA at PHI, Sat 5:00 | No designation. PHI has CB Tariq Woolen and CB Kelee Ringo OUT | 19.34 |
| RB | Bijan Robinson | ATL at WAS, Sun 1:00 | No designation | 20.43 |
| RB | Dylan Sampson | CLE at NYG, Sun 1:00 | No designation. **Judkins is OUT (concussion)** again. ESPN proj rose 8.91 → 11.88 | 11.88 |
| WR | Tetairoa McMillan | CAR vs CIN, Sun 1:00 | No designation | 15.33 |
| WR | Luther Burden III | CHI at BUF, Sat 8:20 | No designation. TE Colston Loveland is OUT | 12.74 |
| TE | Chig Okonkwo | WAS vs ATL, Sun 1:00 | No designation | 9.44 |
| FLEX | CeeDee Lamb | DAL at LAR, Sun 4:25 | No designation. TE Jake Ferguson is Q (knee/ankle) | 21.32 |
| FLEX | Josh Downs | KC vs NE, Mon 8:15 | No designation. KC and NE list no one | 9.84 |
| D/ST | Jets D/ST | NYJ at ARI, Sun 4:05 | ARI QB Carson Beck is Q (back) | 9.49 |

No starter is Q/D/O or on bye. (A CBS "Sampson ruled out for Week 15" item turned up in search. It is from **Dec 12, 2025** and doesn't apply.)

FLEX/RB ranking of all eligible players (ESPN proj): Lamb 21.32 > Bijan 20.43 > McMillan 15.33 > Burden 12.74 > Sampson 11.88 > Downs 9.84 > Ekeler 7.88 > Freiermuth 7.74 > Flournoy 7.63 > Tucker 7.48 > Black 6.22. QB: Darnold 19.34 > Mendoza 17.42. D/ST: Jets 9.49 > Panthers 6.47.

## Bench
Mendoza, Tucker, Freiermuth, Ekeler, Flournoy, Black and Panthers D/ST have no designations of note. Ekeler and Okonkwo play for Washington, which lists only Dyami Brown and Omenihu OUT.

## Free agents ($0, ESPN FREEAGENT as of 2026-12-19 11:11Z; re-check on ESPN)
There is no hole, so no stream. The best FA QB is Matthew Stafford (LAR vs DAL, 19.91, full practice, elbow), only +0.57 over Darnold. Adding him would cost a drop, and he faces Lamb's Cowboys. The best FA D/ST is Commanders (8.2), below Jets.

## Sunday watch
- Darnold and Burden play Saturday, so there are no Sunday swaps for them.
- Beck's status (ARI) affects Jets D/ST. ARI backup Kedon Slovis is a free agent in Mongo.
- Opponent: Jordan Love 26.35, and Corum and Kyren Williams both start from the LAR backfield. Rams pass rusher Myles Garrett is Q.

## Freshness
- ESPN snapshot 2026-12-19 11:11Z (~4h old). The Saturday board hasn't landed. The latest board is from 2026-12-16 06:39Z (FantasyPros pull at the same time).
- Repository roster: newest import is 2026-10-28 (52 days). Reconcile says NEEDS_INGEST (18 moves). Advice uses ESPN state, and Codex should ingest `intelligence/reconcile/pending/`.
- Grok Pulse 2026-12-17 11:15Z (~2 days old). It reported Lamb not on the injury report and Judkins in protocol, both consistent with Friday statuses. It didn't change any call.

Sources: [NFL.com Week 15 injury report](https://www.nfl.com/news/nfl-week-15-injury-report-2026-season); [FanDuel — Stafford full practice](https://www.fanduel.com/research/nfl/player-news/injuries/matthew-stafford-full-participant-in-practice-ahead-of-week-15-against-cowboys-december-20-2026); [CBS — Sampson item (2025, not applicable)](https://www.cbssports.com/fantasy/football/news/browns-dylan-sampson-ruled-out-for-week-15).

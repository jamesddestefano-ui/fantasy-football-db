# Mongo Brain — Week 14 Saturday injury update (2026-12-12 ~10:20 AM ET)

Tom Brady of Ass (JDD), 4-9, vs T.N.T (FFT, 5-8). ESPN projections on current slots (2026-12-12T04:06:57Z snapshot): **120.09 vs 120.35**, a coin flip. Close calls stay on projection and role, with no tilt toward floor or upside.
Roster and slots come from `data/espn_api/latest.json` (2026-12-12T04:06:57Z). FAAB $27. Roster is 16/16 (Tre Tucker and Panthers D/ST were added as free agents on 12-10, and Packers D/ST was dropped).

**No lineup changes and no new DECISION** (rule 011). The ESPN lineup already matches `mongo-2026-w14-lineup-001` as amended by `mongo-2026-w14-add-panthers-dst-001`. Tucker fills the FLEX slot and Panthers D/ST plays at D/ST.

## Starter check (final Friday Dec 11 reports, NFL.com Week 14)

| Slot | Player | Game | Status |
|---|---|---|---|
| QB | Fernando Mendoza | LV vs LAC | No designation |
| RB | Bijan Robinson | ATL at CLE, 1 PM | No designation. Rain is ~60% likely with 11–15 mph wind |
| RB | Dylan Sampson | CLE vs ATL, 1 PM | No designation. **Judkins OUT (concussion)**, and Monken said Sampson gets the "heavy dose." ESPN proj 13.72 (up from 9.06) |
| WR | Tetairoa McMillan | CAR vs NO, 1 PM | No designation |
| WR | Luther Burden III | CHI at MIA, 1 PM | No designation. Loveland OUT, Swift Q |
| TE | Chig Okonkwo | WAS vs HOU, 1 PM | No designation. Jayden Daniels practiced fully with no designation, which removes the Tuesday trigger |
| FLEX | Josh Downs | KC at CIN, 1 PM | No designation. Rain is the week's worst weather, but no heavy rain is forecast |
| FLEX | Tre Tucker | LV vs LAC | No designation. **Brock Bowers Q (ankle), limited** (he is also the opponent's TE) |
| D/ST | Panthers D/ST | CAR vs NO, 1 PM | Saints QB Tyler Shough is OUT, so NO starts a backup |

No starter is Q/D/O or on bye.

## Bench
Lamb and Flournoy: DAL bye. Sam Darnold (SEA vs NYG): no designation. Austin Ekeler: full practice, no designation. Kaelon Black: no designation. Pat Freiermuth (PIT at JAX, MNF): no designation. Jets D/ST: bench.

FLEX/RB ranking of all eligible players (ESPN proj): Bijan 19.14, Sampson 13.72, Downs 11.12, **Tucker 8.44**, Ekeler 7.61, Freiermuth 6.72, Black 5.45. D/ST: Panthers 8.58 > Jets 6.39.

## Free agents
There is no hole, so no $0 stream. The roster is full.

## Sunday watch
- Bowers (opponent's TE and Tucker's teammate): if he sits, Tucker's target share should rise and the opponent loses ~16 projected points.
- Rain in CLE and CIN at 1 PM affects Bijan, Sampson and Downs. They still start.
- Opponent: Jaylen Wright (MIA) starts. Dolphins RB Ollie Gordon II is Doubtful, which may give Wright more work.

## Freshness
- ESPN snapshot 2026-12-12 04:06Z (~11h old, within 24h). The Saturday board has not landed, so the board is Tuesday's (2026-12-09 00:10Z).
- Repository roster: newest import is 2026-10-28 (45 days). Reconcile says NEEDS_INGEST (18 moves including Tucker/Panthers 12-10). Advice uses ESPN state, and Codex should ingest `intelligence/reconcile/pending/`.
- Grok Pulse 2026-12-12 09:18Z (Sampson workload, Ekeler full). **PULSE_CONFLICT (carried):** Pulse still lists Deshaun Watson on IR and Packers D/ST on the roster, but ESPN shows neither. ESPN governs.

Sources: [NFL.com Week 14 2026 injury report](https://www.nfl.com/injuries/league/2026/REG14); [CBS — Sampson added work](https://www.cbssports.com/fantasy/football/news/browns-dylan-sampson-added-work-in-store-this-week/); [DK Network — Sampson with Judkins out](https://dknetwork.draftkings.com/2026/12/09/is-dylan-sampson-a-must-start-if-quinshon-judkins-sits-in-week-14/); [SBR Week 14 weather 2026](https://www.sportsbookreview.com/picks/nfl/week-14-weather-report-2026/); [USA Today — Ekeler not on report](https://www.usatoday.com/story/sports/fantasy/player-updates/2026/12/11/fantasy-commanders-rb-austin-ekeler-not-on-week-14-injury-report/93200041007/); Grok Pulse 2026-12-12.

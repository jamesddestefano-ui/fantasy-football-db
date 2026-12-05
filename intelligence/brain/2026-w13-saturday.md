# Mongo Brain — Week 13 Saturday injury update (2026-12-05 ~10:30 AM ET)

Tom Brady of Ass (JDD), 4-8, vs Geno Smith (GENO, 4-8). ESPN projections on current slots (2026-12-04T19:41Z snapshot): **128.94 vs 128.18**, a coin flip. Tuesday's board had James as a 23-point underdog, but that was before the Watson/Flournoy/Jets slot fixes. Close calls stay on projection/role; no tilt toward floor or upside.
Roster and slots come from `data/espn_api/latest.json` (2026-12-04T19:41:23Z). FAAB $27.

**No lineup changes. No new DECISION** (rule 011; the standing lineup is `mongo-2026-w13-lineup-001` as amended by `mongo-2026-w13-flex-downs-001`).

## Starter check (Friday Dec 4 final reports)

| Slot | Player | Game | Status |
|---|---|---|---|
| QB | Sam Darnold | SEA vs DAL, Mon 8:15 PM | No designation (NFL.com: no DAL/SEA players listed) |
| RB | Bijan Robinson | ATL vs DET, 1 PM | No designation; full Thu/Fri (Pulse). ATL QB Penix Q (back) |
| RB | Dylan Sampson | CLE vs CIN, 1 PM | No designation. Leads CLE RBs in snaps/routes; Judkins gets the carries |
| WR | CeeDee Lamb | DAL at SEA, Mon | No designation |
| WR | Tetairoa McMillan | CAR at MIN, 4:25 PM | No designation (Panthers Friday report) |
| TE | Chig Okonkwo | WAS at TEN, 1 PM | No designation; full all week |
| FLEX | Luther Burden III | CHI vs JAX, 1 PM | No designation. Bears TE Colston Loveland OUT, so more targets are available |
| FLEX | Josh Downs | KC at LAR, played Thu | Locked |
| D/ST | Packers D/ST | GB at NO, 1 PM | Saints QB Tyler Shough OUT (shoulder): Packers D/ST gets a backup QB |

No starter is Q/D/O or on bye.

## Bench
Austin Ekeler: cleared, full Friday, off the report. Kaelon Black: no designation. Ryan Flournoy: Mon. Pat Freiermuth: **Q (illness)**, SNF. Fernando Mendoza: LV bye. Jets D/ST: bye.

Ranking of unplayed RB/FLEX options (ESPN proj.): Bijan 22.37, Burden 12.77, **Sampson 9.62**, Ekeler 9.51, Black 6.99, Flournoy 6.47, Freiermuth 6.10 (Q). Sampson keeps RB2 over Ekeler: the projections are tied, but Sampson has the PPR route share (16 catches over the last four games, 22 routes vs LV), while Ekeler has averaged ~5.9 since Week 6.

## Roster note
Deshaun Watson is **no longer on the ESPN roster** (present 12-03 13:17Z, gone 12-04 19:41Z). No transaction was captured in `transactions.json`. Roster is 15/16 with one open spot. No $0 stream is needed this week because there is no hole.

## Sunday watch
- Penix (ATL) Q: if he sits, Bijan could face stacked boxes, but he still starts.
- Monday: Darnold, Lamb and Flournoy all play MNF. There is no QB backup (Mendoza on bye). If Darnold is ruled out before Monday, use the open spot to add a $0 QB from ESPN free agents.
- Opponent: Gibbs, Jefferson, Hockenson, Odunze and Monangai have no designations. Vikings WR Addison is Q.

## Freshness
- ESPN snapshot 2026-12-04 19:41Z (~19.5h old, within 24h). Today's 7:07 AM daily pull and the 9:23 AM Saturday board have not landed. The board is Tuesday's (2026-12-02).
- Repository roster: newest import 2026-10-28 (38 days). Reconcile says NEEDS_INGEST (16 moves, FAAB $54 repo vs $27 ESPN). Advice uses ESPN state, and Codex should ingest `intelligence/reconcile/pending/`.
- Grok Pulse 2026-12-05 09:20Z (Ekeler cleared; it still lists Watson on IR, but ESPN no longer shows him).

Sources: [NFL.com Week 13 injury report 2026](https://www.nfl.com/news/nfl-week-13-injury-report-2026-season); [Panthers.com Week 13 Friday report](https://www.panthers.com/news/week-13-friday-injury-report-starting-tackles-listed-as-questionable-monroe-freeling-rasheed-walker-panthers-vikings); [Athlon — Browns Week 13 statuses](https://athlonsports.com/nfl/cleveland-browns/two-questionable-two-out-for-week-13-home-game-vs-cincinnati-bengals); [TWSN — Sampson snap lead](https://twsn.net/2026/12/03/what-dylan-sampsons-snap-lead-means-for-quinshon-judkins); Grok Pulse 2026-12-05.

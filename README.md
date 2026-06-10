# 2026 FIFA World Cup — Pre-Tournament Predictions

Machine learning predictions for the 2026 FIFA World Cup, published **June 10, 2026** —
before the first ball is kicked.

The model and methodology are withheld. After the tournament concludes, prediction accuracy
will be evaluated and the methodology may be published.

---

## Top-Level Prediction

**Champion: Spain**

| Round | Match | Predicted Winner |
|-------|-------|-----------------|
| Final | Spain vs France | **Spain** (68.6% probability) |
| Semi-Final | Brazil vs Spain | **Spain** (63.8%) |
| Semi-Final | France vs Australia | **France** (74.1%) |

---

## Title Odds (10,000 simulations)

| Team | P(Champion) |
|------|-------------|
| Spain | 19.9% |
| Argentina | 12.5% |
| France | 8.1% |
| England | 8.1% |
| Brazil | 5.9% |
| Germany | 5.3% |
| Portugal | 4.8% |
| Netherlands | 4.1% |
| Belgium | 3.2% |
| Mexico | 2.8% |

Full odds for all 48 teams: [`predictions/title_odds.json`](predictions/title_odds.json)

---

## Full Bracket Prediction

- Group stage (all 12 groups): [`predictions/group_stage.json`](predictions/group_stage.json)
- Knockout rounds (R32 → Final): [`predictions/bracket.json`](predictions/bracket.json)

### Dashboard Screenshots

Taken from the live dashboard on June 10, 2026:

| Screenshot | Description |
|------------|-------------|
| ![Bracket](pics/1.png) | Main bracket — Model predicts Spain |
| ![Groups A-C](pics/2.png) | Group Stage: Groups A, B, C |
| ![Groups D-F](pics/3.png) | Group Stage: Groups D, E, F |
| ![Groups G-I](pics/4.png) | Group Stage: Groups G, H, I |
| ![Groups J-L](pics/5.png) | Group Stage: Groups J, K, L |
| ![R32 & R16](pics/6.png) | Round of 32 and Round of 16 |
| ![QF through Final](pics/7.png) | Quarter-Finals, Semi-Finals, Final |

---

## Proof of Pre-Tournament Publication

See [`VERIFICATION.md`](VERIFICATION.md) for the SHA-256 fingerprint of the prediction
files and instructions to verify the blockchain timestamp anchor.

**Short version:** run this after cloning to confirm the files haven't changed:
```bash
cat predictions/bracket.json predictions/group_stage.json predictions/title_odds.json | sha256sum
# Expected: fbb3bb6aab2ef3c26ddc49073816ec50c4a9a4aa05b76dd876e68cc158935239
```

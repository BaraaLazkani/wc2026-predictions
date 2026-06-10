# Prediction Verification

These predictions were generated and published on **June 10, 2026** — the day before the
2026 FIFA World Cup opening match (June 11, 2026).

## SHA-256 Fingerprint

The SHA-256 hash of the combined prediction files (bracket.json + group_stage.json + title_odds.json,
concatenated in that order) is:

```
fbb3bb6aab2ef3c26ddc49073816ec50c4a9a4aa05b76dd876e68cc158935239
```

To reproduce and verify this hash yourself:

```bash
cat predictions/bracket.json predictions/group_stage.json predictions/title_odds.json | sha256sum
```

The expected output is:
```
fbb3bb6aab2ef3c26ddc49073816ec50c4a9a4aa05b76dd876e68cc158935239  -
```

Any mismatch means the prediction files have been altered after publication.

## Why a Hash?

Git commit timestamps can be set to any date after the fact. The SHA-256 fingerprint
combined with:
- The GitHub push timestamp (server-side, third-party)
- An OpenTimestamps blockchain anchor (see below)
- A Wayback Machine snapshot of this repository

...provides multiple independent proof layers that these predictions existed before the
tournament began.

## OpenTimestamps (Blockchain Proof)

After publishing to GitHub, the hash above was submitted to [opentimestamps.org](https://opentimestamps.org)
to be anchored into the Bitcoin blockchain. The `.ots` proof file is included in this
repository as `predictions/predictions.ots`.

To verify the blockchain timestamp independently:
```bash
pip install opentimestamps-client
ots verify predictions/predictions.ots --digest fbb3bb6aab2ef3c26ddc49073816ec50c4a9a4aa05b76dd876e68cc158935239
```

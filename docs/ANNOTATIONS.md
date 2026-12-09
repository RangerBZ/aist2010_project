# Reference annotations

The deck lists "annotated tracks / onset precision-recall" as future work. The
tooling for it now exists; what is missing is human labels. This file defines
the format and the workflow so labelled data can be dropped in without code.

## Format

Seconds, sorted or unsorted, anywhere on the timeline:

```json
{
  "onsets": [0.069, 0.302, 0.557, 0.812],
  "beats":  [0.069, 0.557, 1.045, 1.533]
}
```

A chart JSON (`assets/maps/*.json`) is also accepted as a reference; its notes
become onsets and its `timing.beats` become beats. That is useful for
regression checks ("does the new pipeline still produce the chart we approved?")
but it is **not** ground truth.

## Workflow

1. Export detector output as a starting point:

   ```powershell
   python scripts/evaluate_chart.py --chart assets/maps/chart_timbre.json `
     --audio assets/voxel_30s.ogg --export-onsets annotations/voxel_candidates.json
   ```

2. Correct it by ear in an editor: delete false positives, add missed attacks,
   fix beat positions. Keep it in `annotations/` (add that folder to
   `.gitignore` if the labels are large).

3. Score a chart against it:

   ```powershell
   python scripts/evaluate_chart.py --chart assets/maps/chart_timbre.json `
     --annotations annotations/voxel_candidates.json
   ```

Output:

```
reference: voxel_candidates.json  (onsets=433, beats=61)
  onset F1 (tol 0.050s): P=0.412 R=0.397 F1=0.404
  beat  F1 (tol 0.070s): P=1.000 R=1.000 F1=1.000
```

Tolerances: 50 ms for onsets, 70 ms for beats (the `mir_eval` convention).
Change them with `--tolerance` / `--beat-tolerance`.

**Do not** quote a chart-vs-chart comparison as accuracy. Until a human-labelled
file exists, every P/R/F1 number is detector-vs-detector and the deck should keep
saying "not reported".

## Playability audit

Every run now prints a pass/fail audit of rules a human could not violate:

- same-lane notes closer than 0.12 s
- a hold running into the next note in its lane
- jump pairs closer than 0.90 s (airtime is ~0.47 s)

## Hold sustain coverage

With audio available, each charted hold is checked against the energy envelope:
the fraction of its duration that stays above half the onset energy. `mean`/`min`
near 1.0 means the note is genuinely sustained; `weak` lists holds below 0.6,
which are mis-charted (the note is there, the sustain is not).

This is the sustain-offset validation the slides list as future work. It measures
self-consistency, not human agreement.

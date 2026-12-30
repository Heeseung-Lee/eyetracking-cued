# code_Eyetracking_cued: cued type III

Category learning with a spatial cue: in the precue of every testing trial, a white ring marks
the place of ONE of the block's two informative features. Built from `sequential_sample` v10w
(screening, DataPipe saving, bot checks, payment) and `code_ResourceNormalization_3blocks`
(testing: 3 type III blocks). PsychoJS, static files.

## Design (`EXP_VERSION = 'cued-v5-...'`)

- **Display:** the flag of `sequential_sample`; features on an upward-pointing equilateral triangle
  (side 0.21): **A top, B lower-left, C lower-right**, in every block. No fixation cross.
- **Trial:** precue 0.5 s (empty flag; testing: ring) -> three images until the response (F / K,
  max 4 s) -> feedback 1.5 s. The ring goes off when the images appear. Responses faster than
  0.4 s are followed by a 3 s warning.
- **Screening (no ring):** block 1 type I, 10 correct in a row within 80 trials; block 2 type IV,
  7 in a row within 100 trials. Unlike `sequential_sample`, the informative feature of block 1 is at a
  random place (there: always the top), so that screening does not favor the top place.
- **Testing:** 3 blocks x 200 trials (25 shuffled epochs of the 8 flags; `cued-v2`, run 2026-12-23: 168 / 21), new fractals per block.
  The informative pairs are A+B, A+C and B+C, one per block (`idx_answer` 1 / 2 / 3). Both features of
  a pair are 75% predictive alone, the third 50%.
- **Cue:** one feature of the pair, the same for the whole block.

  | cue map | A+B block | A+C block | B+C block |
  |---|---|---|---|
  | 0 | A | C | B |
  | 1 | B | A | C |

  In both maps every place is cued once, informative but not cued once, and uninformative once.
- **Conditions:** 6 block orders x 2 cue maps = **12**; condition = 2 x (block order index) + cue map.
  Drawn from DataPipe when testing starts.
- **Participants are told** that a white circle briefly marks one of the three places, not that
  the place is informative.
- **Pay:** $10 + a bonus per testing block (P < 55%: -$1.00, 55-70%: $0, 70-80%: +$1.00, >= 80%:
  +$2.00; total not below $0), so $10-16 (`cued-v4`: the cut 70% was 65%; `cued-v1` to `v3`: 65% and half these bonuses, $10-13). Screen-outs $1.20 / $1.80 (`cued-v2`: $1.00 / $1.30). About 45 min (estimate from
  `sequential_sample` v10v timing, not piloted).

## Data columns added (per trial, empty in screening)

`cue_dim` (A/B/C), `cue_place` (top/left/right), `uncued_inf_dim`, `uninf_dim`, `cue_on` / `cue_off` (flip
times, s, same clock as `stimulus.started`). At the start of each testing block: `test_condition` (0-11),
`condition_source` (datapipe / random / url), `blocks`, `cue_map`, `block_seq`.
`istm` is the flag shown (the `idx_stm` column can be overwritten by the trial loop's own value).
Missed trials have no RT: do not forward-fill `key_resp.rt`.

## Local check (nothing is sent)

`python3 -m http.server 8000`, then `http://localhost:8000/index.html` with any of
`?skipscreen=1`, `&ntest=16` (trials per testing block), `&nscreen=20`, `&cond=0..11`.

## Before going online

1. DataPipe: new experiment, validation off, **Assign conditions in sequence with 12 conditions**.
   Its ID is in `DATAPIPE_EXPERIMENT_ID` (set: `tC7xqFr4aFYJ`).
2. Google Forms with this study's Prolific codes (set): `FORM_URL_COMPLETED`, `FORM_URL_SCREENED_OUT`.
3. All three are set in both `main.js` and `main-legacy-browsers.js` (the second is `main.js` without the
   lines from `import { core` to `const { round } = util;`).
4. `index.html` still has the Prolific integrity token copied from `sequential_sample`; replace it if
   Prolific gives another one.
5. In Prolific, exclude participants of the earlier versions.

Slides: `images/make_instructions.py` (needs `../attention_cues`); keep its numbers in step with `main.js`.

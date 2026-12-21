# Zero-shot fundus segmentation by general-purpose AI systems: materials

Prepared 21 December 2026 by notebook VB 12 v0.1 from the files of the runs. Nothing was re-run or re-scored to make this folder.

## Contents

- `ledger/request_ledger.csv`: one row per saved request (4036 rows). Stages: vb02, IDRiD segmentation (9 Dec 2026); vb03, DDR lesion photographs, segmentation, and open-weight systems on both datasets (9 Dec 2026); vb04, DDR lesion photographs, presence question (9 Dec 2026); vb06, DDR photographs graded as no retinopathy, segmentation and presence question (10 Dec 2026).
  Columns: stage, system, kind (segmentation or presence, where recorded), dataset, target, image_id, model (identifier as sent), status, error (first 200 characters),
  latency_s, tok_in, tok_out, cost_usd (estimate from list prices, not a billed amount), in_w and in_h (image size as sent), gpu and via (open-weight systems),
  request_text_code (see `request_texts.csv`), answer_saved, file (path of the saved record).
- `ledger/request_texts.csv`: every distinct request text.
- `ledger/fields_captured.csv`: rows with each field by stage and system. A zero means that field was never captured for that stage and system.
- `ledger/summary_by_stage_and_system.csv`: requests, valid answers, median seconds, summed estimated cost.
- `image_lists/`: photograph identifiers for each part. The photographs are not included; IDRiD and DDR are available from their owners.
- `tables/`: per-photograph score tables, presence answers, specialist read tables, protocols for the reads.
- `code/`: the notebooks that made the requests, scored them, and drew the figures.
- `manuscript/`: the tables recording which photographs each figure shows and why. The manuscript and supplement text are with the journal.
- `plans/`: the plans written before each run (see below).
- `raw_answers/`: the saved record (request text, raw text answer, tokens, time) and the returned mask image for every request, by stage, system and target. Images that were not black-and-white masks were left out; `PUSH_INVENTORY.csv` lists them.

## Not included

- The photographs and expert masks (obtain IDRiD and DDR from their owners).
- API keys and tokens. The notebooks read them from the runtime's secret store; none is written in any file here.

## Plans

Each plan was written as a project document before its run. The copies in `plans/` are verbatim, working notes included. Time first saved (UTC):

- VB 02 design (IDRiD, hosted systems): 9 Dec 2026, 15:09.
- VB 03 design (DDR lesion photographs; SAM 3 and Molmo3-8B; paired tests): 9 Dec 2026, 17:14.
- VB 04 design (presence question and gating): 9 Dec 2026, 19:07.
- VB 06 design (photographs graded as no retinopathy): 10 Dec 2026, 05:14.

The protocol for the per-system read is `tables/vb09_per_model_read_protocol.json` if it was on Drive. The paired tests on IDRiD were specified in the VB 03 plan,
after the IDRiD results had been seen.


## Licence

Code and the materials made for this study are released under the Apache License 2.0 (`LICENSE`). IDRiD and DDR keep their own terms and are not redistributed here.

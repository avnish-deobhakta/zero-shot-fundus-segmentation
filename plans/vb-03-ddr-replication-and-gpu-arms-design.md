# VB 03 design: DDR replication of VB 02, plus SAM 3 and Molmo3 on Modal

Written 9 Dec 2026, before any DDR output or any SAM 3 / Molmo3 output was seen. Follows `vb-02-results.md`.

## Question

1. Do the VB 02 results (three general models segment the optic disc near-perfectly and find exudates usably on IDRiD, zero-shot) hold on a second dataset the models are less likely to have memorised?
2. What do the two arms VB 02 could not run do on the same images: SAM 3 with text prompts, and Molmo3-8B?

## Notebook

`VB_03_ddr_replication_and_gpu_arms_v0_1.ipynb` in `MyDrive/jepa_retina/vision_banana/notebooks/`. Runs on a Colab CPU runtime. The two GPU arms run on Modal, started from the notebook (it writes a Modal program and calls `modal run`, the same pattern as IJ 24m). Outputs go to `MyDrive/jepa_retina/vision_banana/vb03/`.

## Fixed in advance

- **Data.** IDRiD segmentation test set (27 images, as VB 02). DDR lesion segmentation: 60 of the 225 test images, drawn once with `numpy.random.default_rng(0)` from the sorted file names and saved to `vb03_ddr_sample.csv`. Lesion-free DDR images stay in the sample (they give false-alarm counts). DDR has no optic disc masks, so DDR targets are MA, HE, EX, SE.
- **API arms.** `nb3_referring` (gemini-nano-banana-3), `astra_polygon` (gpt-6.2-astra), `argon_polygon` (gemini-4-argon). Prompts, settings, input size (2048 px long side) and decoding are VB 02's, unchanged. IDRiD answers are read from the `vb02/` folder and not bought again. The `nb3_semantic` arm is dropped (it failed its VB 02 smoke test with an unexplained token-count error, and it has no bearing on the question).
- **SAM 3.** Hugging Face `facebook/sam3` (`Sam3Model`, `Sam3Processor`), library default thresholds (instance score 0.5, mask 0.5), union of all returned instances. Text prompts copied from Lv et al. 2026 ([doi](https://doi.org/10.1111/exsy.70383)): "optic disc", "retinal microaneurysm", "retinal haemorrhage", "hard exudate in retina", "soft exudate cotton wool spot". This is a re-test of the one published zero-shot IDRiD result (mean Dice 0.022) on our images and scoring.
- **Molmo3-8B.** `allenai/Molmo3-8B`, "Segment the ..." / "Segment every ..." with the VB 02 descriptions, greedy decoding, `max_crops` 24 where the GPU has 30 GB or more, union of all returned masks.
- **Scores.** As VB 02: Dice on images with a non-empty expert mask (an empty or unreadable answer scores 0), bootstrap 95% interval, pooled pixel precision and recall, false alarms on lesion-absent images, different-image floor. Lines: disc 0.85 works / 0.60 partly; lesions 0.40 usable / 0.20 weak.
- **New: lesion-level detection.** Connected components (8-connected) of the expert mask are the lesions. A lesion is found if any predicted pixel touches it; a predicted blob is true if it touches any expert pixel. Reported as recall, precision and F1 per arm and lesion type, pooled over images. Reason: Dice punishes small boundary errors on tiny lesions; this asks the clinical question (did it find the lesion).
- **New: paired tests.** Wilcoxon signed-rank on per-image Dice for every pair of arms, per lesion type, on images with an expert mask that both arms answered; Holm correction within each dataset.
- **Replication rule.** An API arm's IDRiD result for a lesion type replicates if its DDR mean Dice is in the same band (usable, weak, no) or a higher one.

## Predictions (recorded before the run)

| prediction | confidence |
|---|---|
| DDR exudate Dice is 0.05 to 0.15 below IDRiD for the API arms | 70% |
| Astra microaneurysm Dice stays above 0.15 on DDR | 55% |
| SAM 3 lesion Dice below 0.10 on both datasets | 85% |
| SAM 3 optic disc Dice above 0.50 on IDRiD (the published 0.05 reflects that study's set-up, not the model) | 65% |
| Molmo3 optic disc Dice above 0.85 | 70% |
| Molmo3 lesion Dice below 0.20 | 65% |

## Cost, time, data handling

- API: 720 new calls (60 images x 4 lesions x 3 models), about $45 at VB 02's measured cost per call. Budget stop at $100.
- Modal: SAM 3 on L4 / A10G / L40S, Molmo3 on L40S / A100. A few dollars. Weights are cached in the Modal volume `jepa-retina-vb-cache`.
- Time: 45 to 75 minutes estimated; the Modal part is unmeasured.
- Only IDRiD and DDR (both public) leave Drive. Resized PNGs go up to Modal; only small mask PNGs come back (egress is negligible). No BRSET or patient image is touched. Keys and tokens are read from Colab Secrets (`GOOGLE_API_KEY`, `OPENAI_API_KEY`, `HF_TOKEN`, `MODAL_TOKEN_ID`, `MODAL_TOKEN_SECRET`).
- SAM 3 is gated on Hugging Face: the account behind `HF_TOKEN` must have accepted its terms, or that arm stops at its one-image smoke test.

## What was tested before hand-over, and what was not

Tested offline with stand-in API clients and a stand-in Modal client on synthetic IDRiD and DDR folder trees: indexing and sampling, call and cache paths (IDRiD API answers land in `vb02/`), scoring, lesion-level counts (a model that finds one of two exudates gets recall 0.5), paired tests, replication table, figures, resume (no repeat API calls), and the failure paths (no Modal tokens, Modal run fails, one model errors, an API arm fails its smoke test). The generated Modal program loads under the real Modal client 1.7.0.

Not tested: the SAM 3 and Molmo3 inference code against the real models (no GPU here). SAM 3 calls follow the Hugging Face documentation; the Molmo3 calls are the ones that loaded on the T4 in VB 02 up to the out-of-memory point. Each arm starts with a one-image smoke test and stops there if every target fails, so a mistake costs minutes, not the run.

## Limits to keep in mind when reading results

- DDR is also public (2019), so it reduces the training-exposure worry but does not remove it. A truly unseen set would need private images, which must not go to these APIs.
- 60 DDR images; lesion types that are rare in the sample (soft exudates) will have wide intervals.
- One prompt per target, one run. No statement about what tuned prompts or examples could reach.

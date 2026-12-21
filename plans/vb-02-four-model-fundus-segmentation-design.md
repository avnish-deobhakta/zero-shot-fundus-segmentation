# VB 02: zero-shot fundus segmentation, four general models on IDRiD (design and notebook notes, 9 Dec 2026)

Supersedes VB 01 (Nano Banana 3 only; never run). Same images, prompts-per-target rule and scoring as `vb-01-nano-banana-fundus-segmentation-design.md`, widened to four models after Avnish pointed to a Roboflow test in which chat models that write polygons scored slightly above Nano Banana 3.

## Arms

| arm | model | setting | output |
|---|---|---|---|
| `nb3_referring` | `gemini-nano-banana-3` | 2K, thinking high | mask drawn as an image, one target per call |
| `nb3_semantic` | `gemini-nano-banana-3` | 2K, thinking high | one image, five fixed colours |
| `astra_polygon` | `gpt-6.2-astra` (OpenAI Responses API) | reasoning effort low, strict JSON schema | polygons in pixel coordinates (Roboflow's published protocol) |
| `argon_polygon` | `gemini-4-argon` (Interactions API) | thinking high, JSON asked for in the prompt | polygons in 0 to 1000 coordinates (Gemini's native convention) |
| `molmo3_mask` | `allenai/Molmo3-8B` (open weights, Apache 2.0, local GPU) | bfloat16, max_crops 24 on 30 GB or more, else 8 | native mask head, COCO RLE |

Effort settings for Astra (low) and Argon (high) are the ones in the Roboflow ranking that prompted this (Astra low 73.6, Argon high 72.4, Nano Banana 3 71.3 percent mask F1@50, a few industrial images).

## Fixed before any output was seen

- 27 IDRiD test images (IDs 55 to 81), resized to 2048 long side, identical input for every model.
- One description per target (`NOUN` in cell 4), wrapped in each model's documented prompt style. No prompt tuning, one run.
- Dice on images with a non-empty expert mask; failed, refused or unparseable answers count as empty. All returned polygons used (no confidence cut-off).
- Read-out lines: optic disc 0.85 / 0.60; lesions 0.40 / 0.20. Floor: prediction scored against a different image's expert mask.
- Intervals are per arm; no between-arm test is planned at n = 27.

## Notebook

`VB_02_idrid_zero_shot_segmentation_four_models_v0_1.ipynb`, Drive `MyDrive/jepa_retina/vision_banana/notebooks/`. Outputs to `MyDrive/jepa_retina/vision_banana/vb02/`: `raw/<arm>/<target>/` (PNG masks, and a json per call holding the raw text answer, tokens, cost estimate, latency), `vb02_per_image_scores.csv`, `vb02_summary.csv`, `vb02_calls_cost_speed.csv`, `vb02_readout.md`, `figures/vb02_examples.png`, `run_log.txt`.

- Chip: A100 preferred (Molmo3-8B); on CPU the Molmo3 arm is skipped and reported.
- API arms run in background threads (4 workers each) while Molmo3 loads and runs in the foreground.
- Keys: Gemini key (`GEMINI_API_KEY` or `GOOGLE_API_KEY`, or name set in cell 1), `OPENAI_API_KEY`, `HF_TOKEN`; "Notebook access" must be switched on for each.
- Cost guard: one optic disc call per API arm first, projection printed, stop if above `BUDGET_USD` (100); running estimate also capped. Token prices used: Astra $8 / $40, Argon $4 / $20 per million (input / output), Nano Banana 3 $0.05 per 2K image. Expected total roughly $45 to $85, unmeasured.
- Time estimate 60 to 100 minutes, unmeasured.

Tested offline with fake clients on a synthetic IDRiD tree: known Dice values recovered for image, semantic, pixel-polygon and normalised-polygon decoding; cost arithmetic; retry after a 503; unparseable answer; arm dropped at smoke test; missing OpenAI key; no GPU; budget stop; resume with no repeat calls.

Not tested (no keys or GPU in the build session): the real response fields of all three APIs, the usage field names of the Interactions API (cost for Argon falls back to "unknown" if they differ), the Molmo3 loading and mask code (written from the model card), real latency and cost.

## Prior art found on 9 Dec 2026 (quick search, not a full check)

- Lv et al., "From SAM 1 to SAM 3: Benchmarking Zero-Shot Cross-Domain Medical Image Segmentation", Expert Systems 2026: SAM-family zero-shot with text prompts, includes IDRiD with the same five targets. The nearest comparator; its IDRiD numbers have not been extracted yet.
- arXiv 2509.00866, "Can General-Purpose Omnimodels Compete with Specialists? A Case Study in Medical Image Segmentation": the original Nano Banana, zero-shot, on polyp, retinal vessel and breast tumour segmentation. So image-generator segmentation of a fundus (vessels) has been reported.
- "OD-SAM" (Pertanika JST 2026): zero-shot SAM optic disc on IDRiD, 90.7 percent Dice reported.
- Not found so far: DR lesion and optic disc segmentation with Nano Banana 3, GPT-6.2 Astra, Gemini 4 Argon or Molmo3. All four are weeks old or less, so absence means little.

Honest framing: the idea is not new; what would be new is a same-images comparison of the current general models on retinal lesions. A full prior-art check is still owed before any write-up.

## Status

Built 9 Dec 2026, not yet run.

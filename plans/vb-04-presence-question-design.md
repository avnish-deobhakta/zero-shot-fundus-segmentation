# VB 04 design: do the models know when a lesion is absent?

Written 9 Dec 2026, before any answer was seen. Follows `vb-03-results.md`.

## Question

In VB 03 the three API models almost always drew something when asked to segment a lesion type the experts had not marked on DDR (Astra: microaneurysms on 25 of 30 lesion-free images; Argon 30 of 30). Is that because the model cannot tell present from absent, or because "segment every ..." pushes it to draw even when it can tell?

## Notebook

`VB_04_presence_question_v0_1.ipynb` in `MyDrive/jepa_retina/vision_banana/notebooks/`. Colab CPU, no Modal. Outputs in `MyDrive/jepa_retina/vision_banana/vb04/` (`vb04_readout.md`, `vb04_summary.csv`, `vb04_per_image.csv`, `raw/<arm>/<target>/<image>.json`).

## Fixed in advance

- **Images.** The same 60 DDR test images as VB 03 (`vb03/vb03_ddr_sample.csv`); lesion types MA, HE, EX, SE. 240 questions per model.
- **Models and settings.** As VB 02 and VB 03: gemini-nano-banana-3 (thinking high, text answer), gpt-6.2-astra (reasoning low, strict JSON), gemini-4-argon (thinking high). Whether Nano Banana 3 answers a yes/no question in text is untested; it is dropped at its smoke test if it does not.
- **Question.** 'Does this retinal fundus photograph show at least one "{lesion description}"? Look carefully over the whole image before answering. Answer with JSON only, in the form {"present": true or false, "probability": p} ...'. Lesion descriptions are VB 02's. One prompt, one run.
- **Truth.** The expert mask for that lesion type is non-empty.
- **Reported.** Sensitivity and specificity with Wilson 95% intervals, AUC from `probability`, per model and lesion type and pooled.
- **Gating.** A "no" answer blanks that model's VB 03 mask; a "yes" keeps it. No segmentation is redone; the notebook reads `vb03_per_image_scores.csv`. Reported before and after: false alarms on lesion-free images, mean Dice on images with the lesion. Unreadable answers count as "present".
- **Lines (pooled over the four lesion types, per model).** Gating fixes the problem if false alarms fall to 25 percent or less of lesion-free images with a Dice loss of 0.03 or less. Presence detection is good at sensitivity and specificity both 0.80 or more, partial if both 0.60 or more, otherwise poor.

## Predictions

| prediction | confidence |
|---|---|
| Microaneurysm specificity below 0.50 for all three models | 70% |
| Hard exudate specificity above 0.70 for Astra | 60% |
| Gating meets the "fixes" line for no model | 65% |
| Gating cuts false alarms by at least a third for every model | 70% |

## How the result will be read

- High specificity on the question but many false alarms when segmenting: the false alarms are a prompting artefact, and a two-step pipeline (ask, then segment) is the fair way to report these models.
- Low specificity on the question too: the models cannot tell absent from present for that lesion type, and the false alarms stand as a model limitation.

## Cost, time, limits

- Estimated $25 to $35 (Argon about $0.07 a call; Nano Banana 3 text pricing unknown, counted at a $0.05 placeholder), budget stop at $50. Estimated 25 to 40 minutes.
- "Lesion-free" means the DDR annotators marked none; missed small lesions (microaneurysms especially) would make a correct "yes" look like a false alarm. This cannot be resolved without re-reading the images.
- SE has 11 present images; HE has 11 absent. Intervals will be wide per lesion type; the pooled line is the pre-specified read-out.
- Tested offline with stand-in clients (metrics, gating, verdict lines, resume, a model that returns no text). Not tested against the real APIs beyond the call patterns that worked in VB 02 and VB 03.

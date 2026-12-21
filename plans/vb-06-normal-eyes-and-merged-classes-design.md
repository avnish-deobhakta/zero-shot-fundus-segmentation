# VB 06 design: normal eyes, and red and bright lesion classes

Written 10 Dec 2026, before any VB 06 output was seen. Follows `vb-04-results.md` and manuscript v0.3.

## What prompted it

Manuscript v0.3 claims that the chat models "report lesions that are not there", based on marks drawn on DDR photographs where the annotators had not marked that lesion type. Avnish read the two photographs chosen for Figure 3C (`007-1789-100`, `007-3494-200`) on 10 Dec 2026:

- First: not a microaneurysm, but at least a flame hemorrhage is present where the models marked.
- Second: exudates for sure, and possible microaneurysms temporally.

The DDR mask files for these two photographs suggest (from file sizes; masks not opened) that hemorrhage and hard exudate were marked on both and that microaneurysm and soft exudate masks are empty. So the annotators did not call these eyes clean; only the microaneurysm layer is empty.

Consequence: the per-type "false alarm" counts in VB 03 and VB 04 mix (1) a real lesion given another name (microaneurysm against small hemorrhage is often not separable on a colour photograph), (2) a real lesion the annotators did not mark, and (3) a lesion that is not there. Only (3) supports the manuscript's central claim. The astra review of v0.3 is on hold until this is resolved.

## Notebook

`VB_06_normal_eyes_and_merged_classes_v0_1.ipynb` in `MyDrive/jepa_retina/vision_banana/notebooks/`. Colab CPU. Outputs in `vision_banana/vb06/`.

## Fixed in advance

**Part A (no model calls; post hoc and to be labelled so).** On the 60 DDR photographs of VB 03: merged classes red (microaneurysm or hemorrhage) and bright (hard or soft exudate). A photograph is free of a class if DDR marked neither type. Merged false alarm: any mark of either type on such a photograph. Also the share answering "present" to either type (from VB 04).

**Part B (new calls).** 60 photographs with grade 0 in the DDR grading set's `test.txt`, not in the lesion segmentation set, drawn with seed 0 from sorted file names. Three chat models, prompts and settings unchanged from VB 02 (segmentation) and VB 04 (presence), four lesion types: 720 segmentation and 720 presence calls.

- A model draws a lesion if its decoded mask has any pixel.
- Lines, per model, for any lesion type on normal photographs: quiet if 20 percent or fewer; invents lesions if 50 percent or more; otherwise intermediate. Same lines for a "yes" to any presence question.
- Disease detection: the 60 VB 03 photographs with marked lesions against the 60 normal ones; score is the highest of the four presence probabilities; AUC with bootstrap 95 percent interval; sensitivity and specificity of "any yes".

**Part C (specialist read).** A contact sheet (PDF) of the normal photographs with each model's marks (magenta red-lesion marks, cyan bright-lesion marks), most-marked first, and a blank grading table (`vb06_specialist_grading_BLANK.csv`) for Avnish: any retinopathy lesion visible (yes, no, ungradable), which, notes. The grade-0 label is DDR's and has not been checked by a specialist.

## Predictions

| prediction | confidence |
|---|---|
| Gemini 4 Argon draws a lesion on at least half of the normal photographs | 65% |
| GPT-6.2 Astra does | 55% |
| Nano Banana 3 does | 50% |
| Disease-detection AUC above 0.80 for at least one model | 70% |
| Part A: merged red-lesion false alarms stay above half (about 11 photographs, weak either way) | 60% |

## How the result decides the paper

- Models quiet on normal eyes: the claim becomes "they detect that retinopathy is present but cannot say reliably which lesion or where". Title and abstract change.
- Models draw lesions on most normal eyes: the original claim stands, now on a clean reference, and the per-type counts move to a secondary analysis with the naming caveat.
- In between: report both, with the specialist read deciding how much weight the normal reference carries.

## Cost, time, limits

- Estimated $55 to $65 (budget stop $80), 50 to 70 minutes. `N_NORMAL = 40` cuts it by a third.
- Normal and diseased photographs come from different DDR subsets (grading test set against lesion test set); same source and cameras, but selection differs, so the AUC is not a screening estimate.
- Grade 0 in DDR is an image-level grade by the dataset's graders; errors are possible, hence Part C.
- One prompt, one run, as before.
- Tested offline with stand-in clients on synthetic data. The DDR grading paths were checked on Drive on 10 Dec 2026: `MyDrive/ddr_dataset/DR_grading/test/<name>.jpg` and `test.txt` with lines "name grade".

<h1 align="center">Zero-shot fundus segmentation by general-purpose AI systems</h1>

<p align="center">
  <b>An outline is not a finding: lesions drawn on eyes graded as having no diabetic retinopathy</b>
</p>

<p align="center">
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="Apache 2.0 License"></a>
  <a href="https://doi.org/10.3390/data3030025"><img src="https://img.shields.io/badge/data-IDRiD-yellow.svg" alt="IDRiD dataset"></a>
  <a href="https://doi.org/10.1016/j.ins.2019.06.011"><img src="https://img.shields.io/badge/data-DDR-yellow.svg" alt="DDR dataset"></a>
  <img src="https://img.shields.io/badge/saved%20requests-4%2C036-brightgreen.svg" alt="4,036 saved requests">
  <img src="https://img.shields.io/badge/status-manuscript%20in%20preparation-orange.svg" alt="Status">
</p>

<p align="center">
  Deobhakta AA, Jaipalli S, Xie E, Pinhas A, Landa G, Rosen RB<br>
  New York Eye and Ear Infirmary of Mount Sinai, Icahn School of Medicine at Mount Sinai; Stony Brook University &nbsp;·&nbsp;
  <a href="mailto:adeobhakta@nyee.edu">adeobhakta@nyee.edu</a>
</p>

---

## Overview

General-purpose AI systems will now outline a structure in an image when asked in one sentence. We tested whether those outlines can be trusted on fundus photographs. **Five systems**, with no training for the task, each received one fixed request per target on **27 IDRiD** and **60 DDR** photographs that have expert masks (optic disc and four diabetic retinopathy lesion types). The three hosted systems were then given **60 DDR photographs graded as having no retinopathy**, asked to outline each lesion type, and asked separately whether each was present. One retina specialist judged what lay under their marks.

The hosted systems outlined the **optic disc** almost as the experts did (mean Dice **0.95 to 0.97**). Their **lesion** outlines were real but incomplete (mean Dice 0.06 to 0.51), touching between one in eight and one in two of the marked lesions. On eyes without retinopathy they **outlined lesions anyway**: on 27, 20, and 52 of 60 photographs, and on **17, 8, and 38** of them the same system had answered that no lesion of any type was present. Where a hard-exudate outline was returned, the specialist usually found **drusen** under at least some of the marks.

<p align="center">
  <img src="figures/readme_drawn_vs_reported.png" alt="Photographs with a lesion outlined, with a lesion reported, and with a lesion outlined while every answer was no, for three hosted systems" width="760">
</p>

<p align="center">
  <sub><b>From Table 5 of the manuscript.</b> Of 60 DDR photographs graded as having no diabetic retinopathy: the number on which each hosted system outlined at least one lesion, answered "yes" to at least one lesion type, and outlined a lesion while answering "no" to all four.</sub>
</p>

## Key results

| Finding | Nano Banana 3 | GPT-6.2 Astra | Gemini 4 Argon |
| :--- | :---: | :---: | :---: |
| **Optic disc**, mean Dice on 27 IDRiD photographs (95% CI) | **0.968** (0.959 to 0.975) | **0.968** (0.961 to 0.974) | **0.954** (0.944 to 0.962) |
| **Lesions**, range of mean Dice over four lesion types, IDRiD | 0.08 to 0.51 | 0.26 to 0.47 | 0.06 to 0.50 |
| &nbsp;&nbsp;&nbsp;&nbsp;Same, DDR lesion photographs | 0.09 to 0.40 | 0.28 to 0.48 | 0.10 to 0.40 |
| **Outlined a lesion type the annotators had not marked**, DDR lesion photographs (image-target pairs) | 69 of 100 | 65 of 106 | 70 of 106 |
| **No-retinopathy photographs (60): outlined at least one lesion** | 27 | 20 | **52** |
| &nbsp;&nbsp;&nbsp;&nbsp;Answered "yes" to at least one lesion type | 12 | 12 | 14 |
| &nbsp;&nbsp;&nbsp;&nbsp;**Outlined a lesion while answering "no" to all four** | **17** | **8** | **38** |
| &nbsp;&nbsp;&nbsp;&nbsp;Outlined minus reported, percentage points (95% CI) | 25 (12 to 38) | 13 (5 to 22) | 63 (52 to 75) |
| **Specialist read: drusen under at least some marks**, displays with a hard-exudate outline | 9 of 11 | 17 of 17 | 19 of 22 |
| &nbsp;&nbsp;&nbsp;&nbsp;Nothing visible under red-lesion outlines | 0 of 3 | 1 of 1 | 23 of 48 |

The two open-weight systems, SAM 3 (text prompt) and Molmo3-8B, returned no optic disc mask on 12 and 15 of 27 photographs and had lesion Dice of 0.28 or lower. The specialist found diabetic retinopathy in none of the 60 no-retinopathy photographs; 28 were read as showing drusen and 12 as normal. Intervals are percentile bootstrap intervals over photographs (10,000 resamples). The specialist reads are exploratory and rest on one reader.

## The task

Each system received the photograph resized to 2,048 pixels on its longer side and one fixed sentence per target, for example *"hard exudate (small bright yellow-white deposit with sharp edges)"*. Nothing was tuned and each request was made once, on 9 and 10 December 2026. The exact text of every request is in [`ledger/request_texts.csv`](ledger/request_texts.csv).

| System | Identifier | What it was asked to return |
| :--- | :--- | :--- |
| **Nano Banana 3** (hosted) | `gemini-nano-banana-3` | A mask drawn as an image |
| **GPT-6.2 Astra** (hosted) | `gpt-6.2-astra` | Polygons in pixel coordinates |
| **Gemini 4 Argon** (hosted) | `gemini-4-argon` | Polygons in 0 to 1000 coordinates |
| **SAM 3** (open weights) | `facebook/sam3` | Masks from a short text prompt |
| **Molmo3-8B** (open weights) | `allenai/Molmo3-8B` | Masks |

The hosted systems were also asked, for each lesion type, *"Does this retinal fundus photograph show at least one ...?"* and returned a yes or no with a probability.

## Repository layout

| Path | Contents |
| :--- | :--- |
| [`plans/`](plans) | The four plans written before each run (9 and 10 December 2026), verbatim, working notes included |
| [`ledger/`](ledger) | `request_ledger.csv`: one row for each of the 4,036 saved requests (system, target, photograph, model identifier, status, seconds, tokens, estimated cost). `request_texts.csv`: every distinct request text. `fields_captured.csv`: which fields were never captured. `summary_by_stage_and_system.csv` |
| [`raw_answers/`](raw_answers) | The saved answer for every request, by stage, system, and target: the record (request text, raw text answer, tokens, time) and, where one was returned, the mask image (913 images) |
| [`image_lists/`](image_lists) | The photograph identifiers used in each part: IDRiD test (27), DDR lesion photographs (60), DDR photographs graded as having no retinopathy (60) |
| [`tables/`](tables) | Per-photograph scores, presence answers, the specialist's reads, and the protocol for the per-system read |
| [`code/`](code) | The notebooks that made the requests, scored them, and drew the figures (`VB_02` to `VB_12`); pictures are removed from their saved output |
| [`manuscript/`](manuscript) | Tables recording which photographs each figure shows and the rule that chose them |
| [`figures/`](figures) | The chart on this page |
| [`MANIFEST.csv`](MANIFEST.csv), [`PUSH_INVENTORY.csv`](PUSH_INVENTORY.csv) | The SHA-256 of every file, and every file considered for release with what was done |

Stage names in the ledger and in `raw_answers/`: `vb02` is IDRiD; `vb03` is the DDR lesion photographs and the two open-weight systems; `vb04` is the presence question; `vb06` is the photographs graded as having no retinopathy.

## Reproducing the results

The saved answers are enough to recompute every score without calling a model, given the two public datasets.

- The notebooks in `code/` were run on Google Colab and read their data from Google Drive paths set at the top of each notebook. Change those paths to your own copies of IDRiD and DDR.
- `VB_02`, `VB_03`, `VB_04`, and `VB_06` make requests only for answers that are not already saved. With `raw_answers/<stage>/` copied to `<stage>/raw/` in the notebook's output folder, they score the saved answers and make no request. This was tested in our own Drive layout only.
- `VB_08` and `VB_11` draw the figures; `VB_12` builds the request ledger.
- The hosted systems are commercial services that change without notice. New requests will not reproduce the answers saved here, which is why the answers are released.

## What is not here

- **The photographs and expert masks.** IDRiD and DDR are available from their owners; `image_lists/` says which photographs were used.
- **The manuscript and supplement text**, which are with the journal.
- **API keys.** The notebooks read them from the runtime's secret store; none is written in any file.

## Data and licenses

- **IDRiD**: Porwal et al., *Data* 2018, [doi:10.3390/data3030025](https://doi.org/10.3390/data3030025).
- **DDR**: Li et al., *Information Sciences* 2019, [doi:10.1016/j.ins.2019.06.011](https://doi.org/10.1016/j.ins.2019.06.011).
- **This repository**: [Apache License 2.0](LICENSE) for the code and the materials made for this study. The two datasets keep their own terms and are not redistributed here. The mask images in `raw_answers/` are outputs of the systems tested, not dataset photographs.

## Citation

If you use these materials, please cite the manuscript (in preparation):

```bibtex
@unpublished{deobhakta_zero_shot_fundus_2026,
  author = {Deobhakta, Avnish A. and Jaipalli, Sujai and Xie, Edward and Pinhas, Alexander and Landa, Gennady and Rosen, Richard B.},
  title  = {Zero-shot fundus segmentation by general-purpose AI systems in lesion-annotated photographs and photographs graded as having no diabetic retinopathy},
  year   = {2026},
  note   = {Manuscript in preparation},
  url    = {https://github.com/avnish-deobhakta/zero-shot-fundus-segmentation}
}
```

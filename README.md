# DataGen OCR Dataset

**JPEG images paired with conversation-style OCR targets for vision-language model fine-tuning and image-to-text recognition, available in Tiny, Small, Medium, and Large sizes.**

- **Dataset sizes:** Tiny — 500 images; Small — 5,000; Medium — 20,000; Large — 100,000.
- **Package layout:** images are stored directly in the dataset root, with annotations and generation metadata in `metadata/`.
- **Primary annotations:** `metadata/all_metadata.json`, a JSON array with one record per image in the selected tier.
- **Dataset version:** 1.0.
- **Documentation inspected and updated:** December 11, 2026.

This is a shared README for all four dataset sizes. Tier names and advertised image counts come from the supplied reference README. The format, examples, and audit findings were verified against a local Large package; the other packages have not been inspected. Package-specific counts, effect proportions, sample membership, and metadata completeness must be checked for your selected tier. No unverified tools, licensing claims, or benchmark results are assumed to apply across tiers.

---

## Preview

The inspected examples contain rendered text panels composited onto photographic backgrounds. These previews use copies of three sample images from the inspected Large package, stored in `example/`; their inclusion in other tiers is not verified. Keep the `example/` folder beside this README to display them. No overlay-generation tool is included.

| Sample | Observed content | Effect category | Beginning of OCR target |
|---|---|---|---|
| `ocr-dataset_datagen_00000` | Multiline quotation on a white panel | `bgblur` | `“Oh,  during  the` |
| `ocr-dataset_datagen_00001` | Multiline dialogue on a white panel | `tone` | `"While  I'm` |
| `ocr-dataset_datagen_00002` | Text mentioning Project Gutenberg | `grit` | `This  website` |
| `ocr-dataset_datagen_00003` | Multiline verse | `bgblur` | `Now are our voices out of` |

<img src="example/ocr-dataset_datagen_00000.jpg" alt="Sample 00000: rendered quotation over a photographic background" width="300">
<img src="example/ocr-dataset_datagen_00001.jpg" alt="Sample 00001: rendered dialogue over an indoor photographic background" width="380">
<img src="example/ocr-dataset_datagen_00002.jpg" alt="Sample 00002: rendered Project Gutenberg-related text with the grit effect" width="380" loading="lazy">

Preview text preserves the stored targets' spacing. Effect categories above come from `metadata/effects_summary.json`.

See the [image–text pair showcase](#image-text-pair-showcase) for each sample image paired with its complete stored OCR target.

---

## Table of Contents

- [What is this?](#what-is-this)
- [Data sources and curation](#data-sources-and-curation)
- [Dataset at a glance](#dataset-at-a-glance)
- [Tasks and label types](#tasks-and-label-types)
- [Annotation format](#annotation-format)
- [Sample transcriptions](#sample-transcriptions)
  - [Image–text pair showcase](#image-text-pair-showcase)
- [Splits](#splits)
- [Quickstart](#quickstart)
- [Tools](#tools)
- [Evaluation metrics](#evaluation-metrics)
- [Baselines](#baselines)
- [Known limitations](#known-limitations)
- [Privacy and ethical use](#privacy-and-ethical-use)
- [Folder structure](#folder-structure)
- [Download the full dataset](#download-the-full-dataset)
- [License](#license)
- [Citation](#citation)
- [Changelog](#changelog)
- [Contributing and contact](#contributing-and-contact)

---

## What is this?

**DataGen OCR** pairs images containing rendered text with an OCR instruction and an expected text response. Choose Tiny, Small, Medium, or Large according to the amount of data needed. The documented annotation format is suitable for adaptation to conversational vision-language model training pipelines.

The documented image–conversation format supports:

- **Image-to-text recognition:** predict the text target associated with an image.
- **VLM instruction fine-tuning:** use the supplied `human` instruction and `gpt` response alongside the image.
- **Robustness analysis:** compare results across the four recorded image-effect categories.
- **Generation analysis:** inspect typography, layout, source text, and effect parameters where per-image metadata is available.

**Not supplied in the inspected package:** word or line bounding boxes, text polygons, per-instance language labels, detection annotations, or official train/validation/test splits. Do not assume these are included in another tier without checking its files. This format alone is not a text-detection benchmark.

---

## Data sources and curation

### Observed sources

The source observations below apply to the inspected Large package, not an independent audit of all four tiers.

| Component | Evidence in the inspected files | Scope of verification |
|---|---|---|
| Text rendering | Per-image metadata records fonts, font sizes, text layout, placement, and render parameters | Inspected sidecars and two image previews show synthetic text panels |
| Background images | All 100,000 `by_sample` values in `background_registry.json` reference `../../DataSources/Images/coco/train2017/` | These are generation-time source references, not bundled source-image paths |
| Text content | Inspected `text_source` values include dialogue, verse, and Project Gutenberg-related text | No complete text-source manifest or language distribution is supplied |
| Labels | `all_metadata.json` provides one image-level OCR response per image | All 100,000 records were parsed and matched to existing JPEG filenames |

The files do not establish a human-review process, deduplication procedure, authorizations, releases, or a full source-license audit. None of those processes should be inferred from the reference README.

### Recorded effect mix

Use your package's `metadata/effects_summary.json` for its actual effect counts. In the inspected **Large package only**, the aggregate summary partitions 100,000 image filenames into four equal groups:

| Summary category | Images | Share | Corresponding `effect_mode` in inspected sidecars |
|---|---:|---:|---|
| `grit` | 25,000 | 25% | `canvas_grit` |
| `lowres` | 25,000 | 25% | `lowres` |
| `tone` | 25,000 | 25% | `tone` |
| `bgblur` | 25,000 | 25% | `bg_blur` |
| `clean_sample` | 0 | 0% | No examples listed |

These counts describe the supplied summary, not an independent visual audit of effect strength. Its filename lists contain 100,000 unique entries and match the annotated image set exactly.

---

## Dataset at a glance

### Dataset sizes

| Tier | Advertised images | Typical experiment scale |
|---|---:|---|
| Tiny | 500 | Loader checks and small proof-of-concept runs |
| Small | 5,000 | Initial fine-tuning experiments |
| Medium | 20,000 | Larger training and ablation runs |
| Large | 100,000 | Full-scale experiments |

These are the four sizes listed in the supplied reference README. Suggested experiment scales are illustrative, not performance guarantees. Record counts and disk usage should be measured from the package you use. Nested membership and preserved splits have not been verified across packages.

### Shared format and package-dependent values

| Field | Description |
|---|---|
| Primary annotations | `metadata/all_metadata.json`, a UTF-8 JSON array |
| Label unit | One image-level conversation and OCR target per record |
| Stored roles | `human` instruction followed by `gpt` target in the inspected format |
| Images | JPEG files at the package root, referenced by `image` |
| Actual image and record counts | Depend on the selected tier; validate after extraction |
| Effect distribution and source coverage | Read the selected package's supporting metadata |
| Detailed per-image metadata | Check sidecar availability for the selected package |
| Language proportions, official splits, release version | Not established across all tiers |

### Large-package audit reference

**The following measurements apply only to the previously inspected 100,000-image copy. They are not expected values for Tiny, Small, or Medium.**

| Field | Verified value or status |
|---|---|
| JPEG images | 100,000 |
| Primary annotation records | 100,000 |
| Unique record IDs / image references | 100,000 / 100,000 |
| Missing image references | 0 |
| Images without a primary annotation | 0 |
| Primary annotation format | UTF-8 JSON array, not JSONL |
| Supervision granularity | One conversation and OCR target per image |
| Conversation roles | `human`, then `gpt`, in every record |
| Instruction variants | 1 |
| Empty or whitespace-only OCR targets | 0 |
| Targets containing line breaks | 99,901 |
| Targets containing U+FFFD replacement characters | 751 |
| Image storage | JPEG files directly in the dataset root |
| Image-file size, combined | 10,442,714,710 bytes, approximately 9.73 GiB |
| Resolution inspection | In a reproducible 100-image sample: widths 300–640 px, heights 295–640 px; not a full-dataset range |
| Most frequent resolution in that sample | 640 × 480, observed 23 times |
| Background mappings in `by_sample` | 100,000, with 100,000 distinct source paths |
| Detailed per-image JSON coverage | All 100,000 expected sidecar IDs present in the latest validation; earlier inspection occurred while files were still appearing |
| Language distribution | Not provided; inspected text includes English |
| Official splits / release version | Not provided / not declared |

The resolution sample used `random.Random(42).sample(range(100000), 100)` against the primary annotation order. JPEG headers, rather than the sidecar `canvas_size` field, were used to inspect image dimensions. The inspection did not decode every JPEG to verify image integrity.

---

## Tasks and label types

- **Recognition target:** `conversations[1]["value"]` in each primary record.
- **Instruction:** `conversations[0]["value"]`, including the `<image>` marker.
- **Record identity:** `id` and the matching `image` filename.
- **Dataset source tag:** the literal key `data source`, whose value is `ocr-dataset_datagen`.
- **Effect membership:** filename lists in `effects_summary.json`.
- **Optional detailed metadata:** source and rendered text, typography, layout, placement, background reference, and effect parameters in available per-image JSON files.

The `human` and `gpt` strings are role names in the stored format; they are not evidence that a person wrote the instruction or that a particular model produced the target. Adapt these fields to the role schema expected by your training framework.

---

## Annotation format

### Primary annotations: `metadata/all_metadata.json`

The file is a **single JSON array**. Load it with `json.load`; do not parse it as one record per line.

The following is the complete stored record for sample `00001`:

```json
{
  "id": "ocr-dataset_datagen_00001",
  "conversations": [
    {
      "from": "human",
      "value": "<image>\nOCR this image section by section, from top to bottom, and left to right. Do not insert line breaks in the output text. If a word is split due to a line break in the image, use a space instead."
    },
    {
      "from": "gpt",
      "value": "\"While  I'm\nnot  in  the  habit\nof  asking  gentlemen\ntheir  names,  I'd  like\nto\ninquire  if\nyours  happens  to  be"
    }
  ],
  "data source": "ocr-dataset_datagen",
  "image": "ocr-dataset_datagen_00001.jpg"
}
```

**Conventions:**

- Resolve `image` relative to the dataset root, not relative to `metadata/`.
- Open JSON files with `encoding="utf-8"` to preserve curly quotes, trademark symbols, and other Unicode characters.
- Targets contain repeated spaces, punctuation, and usually newline characters. Preserve the raw label unless you explicitly define a normalization policy.
- The example instruction requests no line breaks, but stored responses can contain them. Decide whether to revise the instruction or normalize targets before fine-tuning; do not silently mix incompatible policies. See the Large-package audit for measured counts in that copy.
- The field name `data source` contains a space.

### Detailed metadata: `metadata/ocr-dataset_datagen_NNNNN.json`

Available sidecars contain the following field groups:

| Group | Fields observed |
|---|---|
| Identity | `id`, `image` |
| Typography | `font`, `font_size`, `font_color_rgb`, `spacing` |
| Text stages | `text_source`, `text_after_spacing`, `drawn_lines`, `drawn_text`, `expected_ocr` |
| Layout | `layout_mode`, `position`, `canvas_size` |
| Effects | `effect_mode`, `perspective_applied`, `perspective_distortion`, `bg_blurred`, `bg_blur_radius`, `canvas_grit_blur_radius`, `canvas_grit_noise_sigma` |
| Tone | `tone_applied`, `tone_saturation`, `tone_brightness`, `tone_contrast`, `tone_gamma` |
| Generation options | `clean_disable_geom`, `widen_enabled`, `widen_attempts`, `word_split_enabled` |
| Background provenance | `background_src` |

In inspected sidecars, `expected_ocr` matches the primary response. `text_source` can contain material omitted from `drawn_text`; do not substitute the full source text for the image target.

**Geometry warning:** `position` and `canvas_size` are generation metadata, not documented detection labels. For sample `00000`, `canvas_size` is `[259, 359]`, while the JPEG is 427 × 640. No coordinate-transform specification is supplied, so these fields must not be treated as image-level bounding boxes.

### Aggregate supporting metadata

- **`background_registry.json`:** `by_sample` maps sample IDs to background-source paths; `by_source` maps paths back to lists of IDs. The reverse map has inconsistencies described below.
- **`effects_summary.json`:** contains `total_samples`, `mix_requested_effective`, `counts`, `proportions`, and `files_by_type`.

---

## Sample transcriptions

These are exact leading excerpts from the primary OCR targets. Here `\n` represents a stored newline, not a literal backslash followed by `n`.

| Image | Target excerpt | Notes |
|---|---|---|
| `ocr-dataset_datagen_00000.jpg` | `“Oh,  during  the\nengagement,  of` | Curly opening quote and double spaces |
| `ocr-dataset_datagen_00001.jpg` | `"While  I'm\nnot  in  the  habit` | Straight quote and retained line break |
| `ocr-dataset_datagen_00002.jpg` | `This  website\nincludes  information  about  Project\nGutenberg™,` | Unicode trademark symbol |
| `ocr-dataset_datagen_00003.jpg` | `Now are our voices out of\ntune,` | Multiline verse |

Read the JSON for complete targets; do not use these abbreviated excerpts as training labels.

### Image-text pair showcase

Each example below embeds an actual dataset JPEG followed by its **complete, unmodified OCR target** from the inspected package's `metadata/all_metadata.json` (`conversations[1]["value"]`). The text blocks preserve stored line breaks, repeated spaces, case, and Unicode punctuation. These illustrate the format for any tier; they are not newly generated model predictions or a guarantee that these IDs occur in every package.

The image paths are relative to this README and point into `example/`, which contains only copies of the three images displayed here. Keep that folder beside the README when moving or publishing the document; the images are embedded by reference, not encoded into the Markdown file. Original dataset images and annotation image paths remain unchanged.

#### Pair 1 — Background blur

**Sample:** `ocr-dataset_datagen_00000` · **Effect group:** `bgblur`

**Input image**

<img src="example/ocr-dataset_datagen_00000.jpg" alt="OCR input for pair 1: quotation rendered on a white panel over a photographic background" width="427" loading="lazy">

**Expected OCR text**

```text
“Oh,  during  the
engagement,  of
course,  one  expects
a  man  to  be perfect.
I
didn't  think  he
was  going  to  keep
```

#### Pair 2 — Tone adjustment

**Sample:** `ocr-dataset_datagen_00001` · **Effect group:** `tone`

**Input image**

<img src="example/ocr-dataset_datagen_00001.jpg" alt="OCR input for pair 2: dialogue rendered on a white panel over an indoor photographic background" width="500" loading="lazy">

**Expected OCR text**

```text
"While  I'm
not  in  the  habit
of  asking  gentlemen
their  names,  I'd  like
to
inquire  if
yours  happens  to  be
```

#### Pair 3 — Canvas grit

**Sample:** `ocr-dataset_datagen_00002` · **Effect group:** `grit`

**Input image**

<img src="example/ocr-dataset_datagen_00002.jpg" alt="OCR input for pair 3: Project Gutenberg-related text rendered with the grit effect" width="640" loading="lazy">

**Expected OCR text**

```text
This  website
includes  information  about  Project
Gutenberg™,
including  how  to  make donations
to  the  Project  Gutenberg
Literary
Archive  Foundation,
how  to help  produce  our
new  eBooks,
and  how
to
subscribe  to  our
email  newsletter  to
```

**Interpretation:** the target covers the rendered text panel, not necessarily incidental text in the background. Do not append missing source-text endings or “correct” spacing based on the excerpts. The instruction/target line-break mismatch discussed in [Known limitations](#known-limitations) remains visible in these exact pairs.

---

## Quickstart

The following examples use only the Python standard library. No package installation is required. Run Python from the extracted dataset root of **any tier**—the directory containing the JPEGs and `metadata/`. The examples use `Path.cwd()` so they do not depend on a particular folder name or Windows path.

### Load a record and its image path

```python
import json
from pathlib import Path

root = Path.cwd()

with (root / "metadata" / "all_metadata.json").open(encoding="utf-8") as handle:
    records = json.load(handle)

if not isinstance(records, list) or not records:
    raise ValueError("Expected a nonempty JSON array of image records")

record = records[0]
image_path = root / record["image"]
if not image_path.is_file():
    raise FileNotFoundError(image_path)

prompt = record["conversations"][0]["value"]
target = record["conversations"][1]["value"]

print(f"Loaded {len(records):,} records")
print(f"Sample: {record['id']}")
print(f"Image exists: {image_path.is_file()}")
print(f"Target lines: {len(target.splitlines())}")
```

The first line reports the actual record count: 500 for a complete Tiny package, 5,000 for Small, 20,000 for Medium, or 100,000 for Large. The sample ID and number of target lines depend on the package's first record. `Image exists: True` confirms that its referenced JPEG is present.

### Check primary annotation integrity

This checks the primary record schema and image pairing, and reports label and sidecar caveats. It does not decode the JPEGs, validate generation geometry, or certify label accuracy.

```python
import json
import os
from pathlib import Path

root = Path.cwd()
metadata = root / "metadata"

with (metadata / "all_metadata.json").open(encoding="utf-8") as handle:
    records = json.load(handle)

assert isinstance(records, list) and records, "Expected a nonempty JSON array"
tiers_by_count = {500: "Tiny", 5_000: "Small", 20_000: "Medium", 100_000: "Large"}
assert all(
    set(record) == {"id", "image", "conversations", "data source"}
    for record in records
)
assert all(
    isinstance(record["id"], str)
    and isinstance(record["image"], str)
    and record["image"] == record["id"] + ".jpg"
    and record["data source"] == "ocr-dataset_datagen"
    for record in records
)
assert len({record["id"] for record in records}) == len(records)
assert len({record["image"] for record in records}) == len(records)
assert all(
    isinstance(record["conversations"], list)
    and len(record["conversations"]) == 2
    and [turn["from"] for turn in record["conversations"]] == ["human", "gpt"]
    and all(isinstance(turn["value"], str) for turn in record["conversations"])
    for record in records
)

with os.scandir(root) as entries:
    image_names = {
        entry.name for entry in entries
        if entry.name.endswith(".jpg") and entry.is_file()
    }
assert image_names == {record["image"] for record in records}
targets = [record["conversations"][1]["value"] for record in records]
assert all(target.strip() for target in targets)

with os.scandir(metadata) as entries:
    sidecar_ids = {
        Path(entry.name).stem for entry in entries
        if entry.name.startswith("ocr-dataset_datagen_")
        and entry.name.endswith(".json") and entry.is_file()
    }
missing_sidecars = sum(record["id"] not in sidecar_ids for record in records)

print(f"Validated {len(records):,} records and image references")
print(f"Tier by record count: {tiers_by_count.get(len(records), 'Custom or incomplete package')}")
print(f"Targets with newlines: {sum(chr(10) in target for target in targets):,}")
print(f"Targets with U+FFFD: {sum(chr(0xFFFD) in target for target in targets):,}")
print(f"Missing optional per-image sidecars: {missing_sidecars:,}")
```

The output is computed from the selected package; there are no fixed Large-only assertions or label-quality counts. Tier identification is based on record count only, not verified provenance. A different count is reported as a custom or incomplete package rather than rejected solely for its size. Check the reported count against the tier you obtained. Run validation after extraction or copying has finished. Python assertions must be enabled; do not run this check with `python -O`.

---

## Tools

No standalone tooling directory, dependency manifest, training code, or conversion scripts were present in the inspected dataset folder.

| Available resource | Purpose |
|---|---|
| Quickstart loading example above | Parse primary annotations and resolve an image path |
| Quickstart validation example above | Check record structure, image pairing, and selected label caveats |
| `metadata/effects_summary.json` | Select image filenames by recorded effect category |
| `metadata/background_registry.json` | Inspect background references; reconcile reverse-map inconsistencies before use |
| Available per-image JSON files | Inspect render parameters and intermediate text |

The reference README's `tools/validate.py`, `tools/visualize.py`, `tools/convert.py`, and `tools/load_example.py` are **not included** here. This README does not require or claim those tools exist.

---

## Evaluation metrics

No evaluation implementation or official scoring protocol is bundled. For recognition experiments, the following are suggested reporting choices, not established dataset benchmark rules:

| Task | Suggested metric | Reporting detail |
|---|---|---|
| Image-level OCR | Character error rate (CER) | Character edit distance divided by reference character count; state corpus aggregation |
| Image-level OCR | Word error rate (WER) | Word edit distance divided by reference word count; state tokenization |
| Image-level OCR | Exact match | Fraction of images whose predicted text equals the reference under the declared policy |
| Effect robustness | The above, per effect group | Report each group separately using `files_by_type` |

Declare whether scoring preserves case, Unicode punctuation, repeated spaces, and newlines. Count targets containing U+FFFD in your selected tier and report how they are handled. A whitespace-normalized score should be labeled as normalized and not compared directly with an unnormalized score.

Detection IoU, detection H-mean, and localization-based end-to-end F1 cannot be computed from the supplied labels alone because text-region ground truth is absent.

---

## Baselines

**No verified model results are included in this folder.** No baseline weights, training configurations, evaluation scripts, or result files were found.

| Experiment | Status |
|---|---|
| Zero-shot OCR | Not measured in this inspection |
| Fine-tuned OCR or VLM | Not measured in this inspection |
| Effect-specific recognition | Not measured in this inspection |

For reproducible results, record your model version, training configuration, split manifest, preprocessing and target-normalization policy, and evaluation code. The numerical baselines in the reference README are not results for this inspected copy.

---

## Known limitations

The format-level caveats below can matter for any tier. Exact counts describe only the inspected Large copy and must be recomputed for other packages.

- **Instruction/target mismatch:** the example prompt requests output without line breaks, but targets can retain them; 99,901 did so in the inspected Large copy.
- **Unicode label artifacts:** check for the actual U+FFFD replacement character. The Large audit found 751 affected targets by counting parsed Unicode strings, not terminal-rendering artifacts. Such labels require review; the correct missing character cannot be determined from U+FFFD alone.
- **Detailed metadata coverage:** use aggregate annotations for primary loading and check individual sidecars before opening them. The latest Large validation found all 100,000 expected sidecar IDs; an earlier shortfall occurred while files were still appearing. Other packages must be checked separately, and filename coverage alone does not validate every sidecar's contents.
- **Registry consistency:** compare `by_sample` with `by_source` in your package. The Large audit found 100,000 forward entries, 100,011 reverse entries, and 11 reverse associations disagreeing with the forward map. Do not assume another tier has the same issue or counts.
- **No spatial ground truth:** generation `position` and `canvas_size` are not validated image-space boxes or polygons.
- **Rendered-text target scope:** targets describe the rendered text, not necessarily every incidental word in a photographic background. Source text can also extend beyond the rendered excerpt.
- **Synthetic-domain bias:** the inspected examples are synthetic text panels on photographs; they do not establish coverage of natural documents, receipts, handwriting, signage, or CCTV OCR.
- **No language audit:** language tags and language proportions are not supplied. Do not infer a multilingual distribution from the reference document.
- **No official splits or deduplication report:** source/template leakage and near-duplicate rates have not been established.
- **Limited inspection scope:** only the local Large package was audited; smaller packages have not been independently checked. Two Large images were visually inspected and 100 image headers were sampled for resolution statistics. All 100,000 filenames were matched to records, but a complete image-decoding audit was not performed. The three showcase image files also passed image-file verification.
- **Unspecified provenance and usage terms:** source references alone do not establish permission to redistribute source photographs, fonts, text, or derived images.

---

## Privacy and ethical use

The inspected metadata does not establish that backgrounds were screened for faces, identifiers, addresses, license plates, or other personal information. Do not assume that the privacy guarantees described in the reference README apply to these photographic backgrounds.

- Review images and labels for sensitive content before publishing samples or deploying a trained model.
- Use the dataset for OCR and document-understanding work consistent with the applicable source permissions.
- Do not use it to identify individuals, reconstruct masked information, or target people for surveillance.
- When reporting a potential privacy issue, share the sample ID and a minimal description rather than reposting sensitive image content publicly.

No verified privacy-reporting address or removal procedure is included in this copy.

---

## Folder structure

The tier-independent examples expect the package-root layout below, as verified in the local Large copy. Confirm the layout in your selected package. The number and IDs of images, annotation records, and sidecars depend on the package. The example root is the directory from which to run the Quickstart examples; check metadata coverage after extraction completes.

```text
dataset-root/
  README.md                         This shared document
  example/                          Only the three displayed sample copies
    ocr-dataset_datagen_00000.jpg
    ocr-dataset_datagen_00001.jpg
    ocr-dataset_datagen_00002.jpg
  ocr-dataset_datagen_00000.jpg      Example filename; IDs vary by package
  ocr-dataset_datagen_00001.jpg
  ...                               JPEGs belonging to the selected tier
  metadata/
    all_metadata.json               Primary annotations for this package
    background_registry.json        Background maps, where supplied
    effects_summary.json            Effect counts and groups, where supplied
    ocr-dataset_datagen_00000.json   Available generation sidecars
    ...
```

There is no separate `images/` directory. The inspected copy does not include `samples/`, `assets/`, `docs/`, `tools/`, `baselines/`, `LICENSE`, `CITATION.cff`, or `CHANGELOG.md`.

---

## Download the full dataset

Choose the dataset size appropriate for your experiment:

| Tier | Advertised images | Gumroad purchase link |
|---|---:|---|
| Tiny | 500 | [https://datageekready.gumroad.com/l/OCR-Dataset-tiny](https://datageekready.gumroad.com/l/OCR-Dataset-tiny) |
| Small | 5,000 | [https://datageekready.gumroad.com/l/OCR-Dataset-small](https://datageekready.gumroad.com/l/OCR-Dataset-small) |
| Medium | 20,000 | [https://datageekready.gumroad.com/l/OCR-Dataset-medium](https://datageekready.gumroad.com/l/OCR-Dataset-medium) |
| Large | 100,000 | [https://datageekready.gumroad.com/l/OCR-Dataset-large](https://datageekready.gumroad.com/l/OCR-Dataset-large) |

Obtain the selected package through the provider that supplied your copy. Extract it fully, locate the directory containing `metadata/all_metadata.json`, and run the tier-independent Quickstart checks above. Keep `example/` beside this README if you want its visual examples to remain available; these documentation copies are separate from the package's training images.

---

## License

The **annotations and documentation** in this repo are released under **CC BY 4.0**.

The **images** are licensed under the terms in [`LICENSE`](LICENSE). Synthetic images are CC BY 4.0. Licensed real captures may be used for research and commercial model training but may not be redistributed. Public-domain documents are unrestricted.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg)](LICENSE)

---

## Contributing and contact

For a useful data-quality report, include:

1. Sample ID and image filename.
2. Affected metadata filename and field.
3. The observed issue and, where supported by the image, the proposed correction.
4. The split or preprocessing policy involved, if relevant.
5. Whether copying or extraction had finished when the issue was observed.

Preserve the original annotations when proposing corrections, and keep local changes separate so experiments remain reproducible.

### Support, licensing, and suggestions

📧 **General questions/feature requests:** geekstersv@gmail.com
📧 **Licensing and commercial use:** Commercial use permitted as needed without restriction.

**Already purchased?** To receive your permanent download link, email a proof of purchase (Gumroad receipt or order ID) to **geekstersv@gmail.com**. Once verified, you will get your permanent link.

🔗 **Permanent download link:** [https://drive.google.com/permanent-link-after-verification](https://drive.google.com/file/d/"sample"/view?usp=sharing)

Keep this link private. It is tied to your purchase and is not for redistribution.

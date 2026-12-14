# GI Tract Abnormality Detection (Capsule Endoscopy)

A two-stage YOLOv8 pipeline for video capsule endoscopy frames:

1. **Classify** (`yolov8-cls`): is the frame `normal` or `abnormal`?
2. **Detect** (`yolov8` detection): for abnormal frames, identify and box the finding.

```
frame ──► Stage 1: classifier ──► normal   → stop
                              └─► abnormal → Stage 2: detector → class + bounding box
```

> **Status: planning.** No code, data or trained models yet.
>
> This is a research and learning project. It is not a medical device and must not be used for diagnosis.

## Data

### Sources

| Source | What it provides |
|---|---|
| [Kvasir-Capsule portal](https://datasets.simula.no/kvasir-capsule/) | Official dataset page |
| [OSF repository](https://osf.io/dv2ag/) | `kvasir-capsule-labeled-images.zip` (~521 MB) |
| [simula/kvasir-capsule](https://github.com/simula/kvasir-capsule) | Official two-fold splits (`official_splits/`) and documentation |

The raw video archives (32 GB and 58 GB) are only needed to test on full `.mp4` videos.

`metadata.csv`, which holds the bounding boxes, is described in the GitHub README, but it was not at the repository root when checked in December 2026. Look for it in the dataset download.

### Labeled images

47,238 PNG images in 14 class folders.

| Class folder | Images | Stage 1 label |
|---|---:|---|
| Normal clean mucosa | 34,338 | normal |
| Ileocecal valve | 4,189 | normal (landmark) |
| Pylorus | 1,529 | normal (landmark) |
| Angiectasia | 866 | abnormal |
| Ulcer | 854 | abnormal |
| Foreign body | 776 | abnormal |
| Lymphangiectasia | 592 | abnormal |
| Erosion | 506 | abnormal |
| Blood - fresh | 446 | abnormal |
| Erythema | 159 | abnormal |
| Polyp | 55 | abnormal |
| Blood - hematin | 12 | abnormal |
| Reduced mucosal view | 2,906 | excluded, or a third `low_quality` class |
| Ampulla of Vater | 10 | undecided (normal landmark) |

Totals: **40,056 normal** (34,338 without the landmarks) and **4,266 abnormal**.

## Stage 1: normal vs. abnormal

- Keep the normal landmarks (`Pylorus`, `Ileocecal valve`) in `normal/`, so valves are not flagged as disease.
- The classes are imbalanced at about 9:1. Use class weighting or resampling, and report sensitivity, specificity and per-class recall rather than accuracy alone.

Expected layout for `yolov8-cls`:

```
data/cls/
├── train/{normal,abnormal}/
└── val/{normal,abnormal}/
```

## Stage 2: detection

The boxes come from the same release, in `metadata.csv`, which maps each image filename to a `finding_class` and four corner points (`x1, y1` … `x4, y4`).

A conversion script will:

1. Skip rows with blank coordinates (image-level labels with no box).
2. Take the minimum and maximum of the four x and y values.
3. Divide by the image width and height, read from the image file.
4. Write one `.txt` file per image: `class x_center y_center width height`, all normalized to 0–1.

Which classes actually have boxes still has to be checked against the file.

### Optional extra polyp data

Kvasir-Capsule has only 55 polyp images.

- [HyperKvasir](https://datasets.simula.no/hyper-kvasir/) ([Hugging Face](https://huggingface.co/datasets/SimulaMet-HOST/HyperKvasir)): 1,000 polyp images with bounding boxes. These come from conventional endoscopy, not capsules, so use them for training only and evaluate on capsule images.
- [KvasirCapsule-SEG](https://datasets.simula.no/kvasir-capsule-seg/): boxes and segmentation masks for the 55 capsule polyp images. It covers the same images, so it adds annotations, not new samples.

## Evaluation

- **Do not split frames at random.** Neighboring video frames are nearly identical, so a random split leaks test data into training. Start from `official_splits/` and confirm that no video appears on both sides.
- Use the same split for both stages, so the detector is never tested on frames the classifier trained on.
- Add HyperKvasir images to training folds only.

## Roadmap

- [ ] Download the labeled images, splits and `metadata.csv`
- [ ] Verify class counts and box coverage
- [ ] Script: build the Stage 1 folders from the official splits
- [ ] Train and evaluate the classifier
- [ ] Script: convert `metadata.csv` to YOLO labels
- [ ] Train and evaluate the detector
- [ ] Combine both stages into one inference script
- [ ] Optional: run on full videos

## Citation and terms

Check the dataset's terms before use. The authors release it for research and educational purposes; commercial use and competitions need prior written permission.

```bibtex
@misc{smedsrud2020,
  title     = {Kvasir-Capsule, a video capsule endoscopy dataset},
  author    = {Smedsrud, Pia H and Gjestang, Henrik and Nedrejord, Oda O and N{\ae}ss, Espen and Thambawita, Vajira and Hicks, Steven and Jha, Debesh and Berstad, Tor Jan Derek and Eskeland, Sigrun L and Espeland, H{\aa}vard and Petlund, Andreas and Schmidt, Peter T and Hammer, Hugo L and de Lange, Thomas and Riegler, Michael A and Halvorsen, P{\aa}l},
  year      = {2020},
  publisher = {OSF Preprints},
  doi       = {10.31219/osf.io/gr7bn},
  url       = {https://osf.io/gr7bn/}
}
```

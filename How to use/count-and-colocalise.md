# Count and Colocalise

*Plugins ▸ Toxo Toolkit ▸ Count and Colocalise* (Java plugin, version 24). Needs Bio-Formats (included in Fiji).

Counts host nuclei, parasites and double-labelled parasites on whole folders of images, and can also make Z projections, merges and TIFF copies.

## How to use

1. Arrange the images as `<folder>/<experiment>/<condition>/<images>` (a single experiment, folder or file also works). Any format: CZI, ND, LIF, ND2, TIFF...
2. Run the plugin and go through the dialogs below. Use **Calibrate** to tune the detection on your images before counting.
3. *Esc* stops a run (images already done keep their QC stacks; no result table is written).

Every setting is remembered for the next run and written to `Settings.txt` with the results. Defaults (validated on our invasion assays) are in brackets. **Help** in each dialog explains the same settings.

## Parameters

### 1. What to do

- **I want to**: count objects, make images, or both.
- **Detection settings to start from**: those of your last run, the validated defaults, or the `Settings.txt` of any earlier run.

### 2. Input and outputs

- **Analyse**: a folder (experiments and/or conditions in subfolders), a single folder of images, or a single image file.
- **Images**: multi-channel files, or one TIFF per channel (slide scanner: one folder per slide, a `data` subfolder of `…--W<coverslip>--P<field>--…--<channel>.tif` files; counting only).
- **File types** [`czi nd`]: the extensions to analyse.
- **A file holding several positions or series**: analyse each one as an image (always done for `.nd`).
- **Open the files with** [automatic]: automatic (ImageJ for `.nd` and TIFF, Bio-Formats for the rest), Bio-Formats Importer, Bio-Formats simple opener, or ImageJ only.
- **Parallel** [0]: images analysed at once; 0 = chosen from the processors and memory. Lower it if Fiji runs short of memory; the results do not change.
- **Pixel size** [0.11 µm]: read from each image (this value only for images without one), or this value forced on every image. All areas are in µm².
- **Counting outputs**: annotated QC stacks, results workbook, histogram per experiment, pooled histogram. The CSV files are always written.
- **Images to make**: hyperstack TIFF, maximum Z projection, composite merge of all Z planes, composite merge of the projection.
- **Choose the output folder myself**: otherwise `Results/` inside the input folder.

### 3. What to count

- **What to count**: nuclei (host cells), parasites, double-labelled parasites (needs parasites).
- **Reported measure** [single-labelled]: single-labelled parasites (parasites − double-labelled: the intracellular ones of an invasion assay), all parasites, double-labelled parasites, or double-labelled as % of all parasites. The first three are per 100 host cells when nuclei are counted, per image otherwise.
- **Double labelling** [overlap]: by overlap of each parasite with the marker, by marker objects inside the parasite (beads, a labelled structure), or by the parasite lying inside a marker object (a vacuole, a cell).
- **Poles**: also tell whether the marker sits at the basal or the apical pole of each parasite.
- **QC stack panels**: nuclei, parasites, marker, marker + parasites, poles, all channels; *Each channel also raw* adds each channel without outlines.

### 4. Channels

- One row per channel of the first file: **what it is** (nuclear stain, parasite label, second marker, pole marker, transmission / DIC, not used), its **colour** in the images made, and whether it goes **in the merges**. Suggested from the colours of the file; check them.
- **Channels in another order in some files**: find each channel in every file by its colour in the first one.
- With one TIFF per channel: the word in the file name of each channel [`DAPI`, `FITC`, `Texas`], the subfolder of the TIFFs [`data`], and the pole marker word.

### 5. Double labelling: objects and poles (only when used)

- **Marker objects inside the parasite**: object area [0.1–10 µm²]; its centre at most [0.5 µm] outside the parasite (beads sit on its surface); at least [1] object per double-labelled parasite; split touching objects [yes]; objects counted anywhere on the parasite, only in its centre, or only at an extremity.
- **Parasite inside a marker object**: object area [20–5000 µm²]; the parasite is inside when the minimum overlap of its area lies in the object.
- **Places along the parasite** (long axis, tip to tip): centre = the central [30 %] of its length; extremity = the last [20 %] at each end.
- **Poles**: oriented by the parasite nucleus, a pole marker, or both (if they disagree, the parasite is not oriented); the pole marker marks the basal or the apical pole; parasite nucleus area [0.8–15 µm²]; pole marker threshold factor [2.0] and object area [0.05–5 µm²]; no orientation when the reference lies within [5 %] of the length from the centre.

### 6. Detection settings

| Setting | Nuclei | Parasites | Marker |
|---|---|---|---|
| **Threshold factor**: automatic threshold × factor (above 1 = stricter) | 1.0 | 4.25 | 2.8 |
| **Bright cap**: an object brighter than this × the median is left out of the threshold calculation (still counted); 0 = off | 5 | 5 | 5 |
| **Area** (µm²) | ≥ 105 | 7.25–62.5 | — |
| **Minimum overlap**: % of the parasite that must be marker-positive (or inside the marker object) | — | — | 92 % |
| **Clusters**: an object above this × the median area of its image counts as several (area / median), up to a maximum | on: 1.7, max 4 cells | off: 1.7, max 8 parasites | — |
| **Split touching parasites (watershed)** | — | yes | — |

- **No cell under** [0 = off]: a nucleus smaller than this × the median (a fragment cut off by the watershed) counts as no cell.
- **Nuclei cut by the border** [count them all]: count them all, leave out those touching the border, or leave out those more than half outside.
- **Stop early** [0 = off]: target per condition, in host cells or parasites; each condition is counted image by image until it is reached (the last image counts in full).
- **Minimum per image** [0 = off]: host cells and / or parasites; an image under it is left out of the counts, or counted only if its condition needs it to reach the target.

Set in **Calibrate** only (listed under each block of the dialog):

| Setting | Nuclei | Parasites | Marker |
|---|---|---|---|
| Threshold method | Triangle | Triangle | Triangle |
| Background (rolling-ball radius, px; 0 = none) | 80 | 30 | 30 |
| Blur (Gaussian sigma, px; 0 = none) | 1.5 | 0.8 | 0.8 |
| Minimum circularity | 0.20 | 0.10 | — |
| Split touching nuclei (watershed) | yes | — | — |
| Watershed tolerance (px; higher = fewer cuts) | 0.5 | 0.5 | — |
| Brightness of the preview and QC stacks (display only) | 1 | 1 | 1 |

### Calibrate

- **Next**: count with the settings shown, or calibrate nuclei, parasites or double labelling first.
- **Calibrate on**: one image you choose, one picked at random, or one random image from each condition.
- A preview shows what is counted, next to a slider for every setting of that object class. **At OK**: redraw the preview, keep these values and go back, or discard the changes and go back.

## Output

In `Results/` inside the input folder (or a folder you choose):

- `Raw data.csv` (one row per image); `Data/`: one CSV per condition and the nuclei ROIs; `Parasites.csv` (one row per parasite) when marker objects or poles are scored.
- `Final results <folder>.xls`: summary per experiment and per-image detail, with % of control when a condition name contains "control" or "ctrl".
- Histograms per experiment and pooled (`.png`).
- `Stacks_<folder>/`: one annotated QC stack per image (counts and settings in *Image ▸ Show Info*).
- `Hyperstacks/`, `Projections/`, `Merges/`, `Projection merges/`: the images made.
- `Settings.txt` and `Log.txt`.

The macro version 23.1 (`Source-codes/count-and-colocalise/macro/`) runs the same steps and gives the same results; the two versions read each other's `Settings.txt`.

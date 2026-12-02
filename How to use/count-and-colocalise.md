# Count and Colocalise

*Plugins ▸ Toxo Toolkit ▸ Count and Colocalise* (Java plugin, version 24). Needs Bio-Formats (included in Fiji).

Counts host nuclei, parasites and double-labelled parasites on whole folders of images, and can also make Z projections, merges and TIFF copies.

## How to use

1. Arrange the images as `<folder>/<experiment>/<condition>/<images>` (a single experiment, folder or file also works). Any format: CZI, ND, LIF, ND2, TIFF...
2. Run the plugin and go through the dialogs:
   - **What to do**: count, make images, or both; start from your last run, the validated defaults or the `Settings.txt` of an earlier run.
   - **Input and outputs**: files, pixel size (all areas are in µm²), what to write.
   - **What to count**: nuclei, parasites, double labelling, and the measure reported.
   - **Channels**: what each channel is, and its colour in the images made.
   - **Detection settings**: choose *Calibrate … first* to tune them on your images with a live preview.
3. *Esc* stops a run (images already done keep their QC stacks; no result table is written).

Every option is explained under **Help** in each dialog, and remembered for the next run.

## Output

In `Results/` inside the input folder (or a folder you choose):

- `Raw data.csv` (one row per image); `Data/`: one CSV per condition and the nuclei ROIs; `Parasites.csv` (one row per parasite) when marker objects or poles are scored.
- `Final results <folder>.xls`: summary per experiment and per-image detail, with % of control when a condition name contains "control" or "ctrl".
- Histograms per experiment and pooled (`.png`).
- `Stacks_<folder>/`: one annotated QC stack per image (counts and settings in *Image ▸ Show Info*).
- `Hyperstacks/`, `Projections/`, `Merges/`, `Projection merges/`: the images made.
- `Settings.txt` and `Log.txt`.

The macro version 23.1 (`Source-codes/count-and-colocalise/macro/`) runs the same steps and gives the same results; the two versions read each other's `Settings.txt`.

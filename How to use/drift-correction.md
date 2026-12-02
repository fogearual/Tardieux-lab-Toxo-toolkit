# Drift Correction

*Plugins ▸ Toxo Toolkit ▸ Drift Correction* (Java plugin).

Removes the drift of a movie by following an object that does not move on the coverslip (stuck bead, debris, landmark), then crops the movie to the area present in every frame.

## How to use

1. Open the movie and go to a frame where the fixed object is sharp.
2. Outline the object closely (or click on it with the point tool), then run the plugin.
3. Choose the mode (**Semi-automatic**, the default, asks you only when a detection is doubtful) and the detection (**Similarity**, by correlation, or **Thresholding**).
4. Check the calibration on random frames: **Accept**, or change the settings and **Redraw**.
5. Review the tracking (click on the object to correct a frame, or **Re-track from here**), then **Apply the correction**.

Every option is explained under **Help** in the dialog, and remembered for the next run.

## Output

- Corrected movie `<title>_driftcorr`: all channels, same bit depth and calibration. With the default **Whole pixels** registration, pixel values are unchanged.
- Table `Drift - <title>`: position, shift (px and calibrated unit), score and source of each frame.
- Summary in the Log.

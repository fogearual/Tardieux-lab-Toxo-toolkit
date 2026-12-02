# Time and Scale Stamper

*Plugins ▸ Toxo Toolkit ▸ Time and Scale Stamper* (Java plugin).

Writes the real time on each frame of a movie, adds a scale bar, and exports both as editable SVG files for figures.
The time comes from each frame's original number in the movie: time = (original frame − frame of time zero) × interval. Unlike ImageJ's own Time Stamper, it stays right on a substack of non-consecutive frames.

## How to use

1. Open the movie, or a substack made with *Image ▸ Stacks ▸ Tools ▸ Make Substack*, and run the plugin.
2. Check the original frame numbers (read from the slice labels or the substack title; if none are found, a window asks for them) and the frame interval.
3. Choose the format, position and look of the time, and optionally a scale bar and an SVG file.
4. With **Adjust live**, drag the time and the scale bar on the image or move them with the arrow keys, then **OK**.

Every option is explained under **Help** in the dialog, and remembered for the next run. Running it again replaces its previous time stamps.

## Output

- The time and the scale bar in the overlay (pixels unchanged), or a new RGB copy `<image>_time` with them burned in.
- Optional SVG for Illustrator / Inkscape, next to the image: one file per time point (`<image>_time_svg/`) or one montage (`<image>_time_montage.svg`); the time and the scale bar stay editable text and shapes.
- Table **Time stamps**.

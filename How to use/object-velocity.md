# Object Velocity

*Plugins ▸ Toxo Toolkit ▸ Object Velocity* (macro).

Measures the speed of objects you click by hand on a movie (beads, parasites...).

## How to use

1. Open the movie (or a substack of it) and run the macro.
2. Check the original frame numbers, the frame interval and the pixel size (read from the image).
3. For each object: click it once on each frame where you follow it (next frame: `>` key; Alt+click removes a point), then **OK**. When all objects are done, click **OK** without any point.

Tracks are kept in the ROI Manager: to continue later, open the saved `.zip` and run again.
Every option is explained under **Help** in the dialog, and remembered for the next run.

## Output

- Table **Object speeds**, one row per object: path, displacement, duration, speed, straight-line speed, step speeds, straightness. Rows of other movies are kept, so several movies can be pooled.
- Table **Object steps**, one row per step.
- Mean, SD, SEM and median of the speeds in the Log.
- Next to the image: `<image>_object_tracks.zip`, `<image>_object_speeds.csv` and `<image>_object_steps.csv` (never overwritten).

Speed = distance along the track / time between its first and last point. Times come from the original frame numbers (as in Time and Scale Stamper), so a substack of non-consecutive frames gets the right times.

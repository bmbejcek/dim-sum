# dim-sum

Predicted eclipses of candidate eclipsing binary stars, published before they happen so anyone can check them afterward.

Stars: TIC 219095442, TIC 233061142, TIC 193579687, TIC 313451588 (published 2026-11-28 UTC); TIC 86378094, TIC 400006537 (added 2026-12-01 UTC); TIC 149453688 (added 2026-12-02 UTC). `PREDICTIONS.md` has the times and `predictions.csv` has the same data in machine form. The commit and release times on this repository are the dated record.

## How the times were made

- Eclipse times were measured from public TESS light curves (NASA/MAST, QLP).
- They were measured twice with separately written procedures. The published times are from the second, which also corrects wrong time stamps that exist in some TESS sectors; the errors cover the difference between the two.
- ZTF helped choose between possible periods. NEOWISE, an infrared survey, sees the same eclipses and was not used to find or tune them.

## Please read

- These are **candidates, not confirmed discoveries**. They come from a published machine-flagged list, and a full catalog search is not finished.
- Nothing here has been approved or reviewed by the AAVSO Variable Star Index (VSX).
- Depths are for the TESS band and may differ in other filters.
- TIC 193579687: its eclipse times wander by several minutes, probably because a third star pulls on it, so its error is wide.
- TIC 149453688: a third star shifts its eclipse times by up to half an hour. The times come from a fit of that third star to all measured times, and the error of 10 minutes covers the spread of the fits that agree with them. It has a second eclipse (25 percent deep in TESS, 7 hours long), with its own times in `PREDICTIONS.md`. Two machine transit searches list periods for this star (11.18 days, half of ours, and 4.10 days, the gap between its two eclipses); no catalog found so far gives it a variable type.
- TIC 313451588: only one kind of eclipse is seen, so the orbital period could be twice the value listed. The predicted times do not change.
- No claim of discovery or priority is made. If you observe one of these, the file `PREDICTIONS.md` at this commit is the comparison.

## Data

TESS data are public domain (NASA). ZTF, NEOWISE and SuperWASP are used under their own terms.

# dim-sum

Predicted eclipses of candidate eclipsing binary stars, published before they happen so anyone can check them afterward.

Stars: TIC 219095442, TIC 233061142, TIC 193579687, TIC 313451588 (published 2026-11-28 UTC); TIC 86378094, TIC 400006537 (added 2026-12-01 UTC); TIC 149453688 (added 2026-12-02 UTC); TIC 219863759, TIC 356228198, TIC 406518211 (added 2026-12-03 UTC). `PREDICTIONS.md` has the times and `predictions.csv` has the same data in machine form. The commit and release times on this repository are the dated record.

## How the times were made

- Eclipse times were measured from public TESS light curves (NASA/MAST): QLP, and TGLC for TIC 356228198 and TIC 406518211.
- They were measured twice with separately written procedures. The published times are from the second, which also corrects wrong time stamps that exist in some TESS sectors; the errors cover the difference between the two.
- ZTF helped choose between possible periods. NEOWISE, an infrared survey, sees the same eclipses and was not used to find or tune them.

## Please read

- These are **candidates, not confirmed discoveries**. They come from a published machine-flagged list, and a full catalog search is not finished. Gaia DR4 (released 2026-12-02) already knows three of them as binaries: TIC 86378094, TIC 149453688 and TIC 400006537 (see below).
- Nothing here has been approved or reviewed by the AAVSO Variable Star Index (VSX).
- Depths are for the TESS band and may differ in other filters.
- TIC 193579687: its eclipse times wander by several minutes, probably because a third star pulls on it, so its error is wide.
- TIC 149453688: a third star shifts its eclipse times by up to half an hour. The times come from a fit of that third star to all measured times, and the error of 10 minutes covers the spread of the fits that agree with them. It has a second eclipse (25 percent deep in TESS, 7 hours long), with its own times in `PREDICTIONS.md`. Two machine transit searches list periods for this star (11.18 days, half of ours, and 4.10 days, the gap between its two eclipses). Gaia DR4 (released 2026-12-02) classifies it as an eclipsing binary, without a period for the eclipses, and lists a poorly constrained orbit of about 1505 days. It is a known variable, not a new one.
- TIC 86378094: Gaia DR4 (released 2026-12-02) lists it as an eclipsing binary with a period of 49.68 days. The TESS eclipses repeat every 17.4438 days. It is a known variable, not a new one.
- TIC 400006537: Gaia DR4 (released 2026-12-02) lists a spectroscopic orbit of 17.828 days for it, which matches the period of its eclipses, so the binary and its period are known. Gaia DR4 does not list it as variable.
- TIC 233061142: Gaia DR4 (released 2026-12-02) gives it the class of a solar-like variable and lists an orbit of 22.47 days. The TESS eclipses repeat every 13.1034 days.
- TIC 219863759: a published machine-made list (Qiang et al. 2025) labels it a rotating variable, and another (SCoPe) lists a period of 21.54 days, about half of ours. Gaia DR4 does not list it as variable. It also has a second, much longer eclipse at phase 0.644 (about 7 percent deep in TESS, about 18 hours long), which is not in the list of times.
- TIC 356228198: a published machine-made list (Qiang et al. 2025) labels it a rotating variable, another (Xu et al. 2022) lists it among variable sources without a type, and Gaia DR4 flags it as variable without a class. The last eclipse in the data used here is from July 2022, so its times assume that the period has not changed since.
- TIC 406518211: a published machine-made list (Qiang et al. 2025) labels it a rotating variable, and Gaia DR4 gives it the class of a solar-like variable. Its depth differs between TESS sectors in the light curves used (21 to 28 percent).
- TIC 313451588, TIC 356228198 and TIC 406518211: only one kind of eclipse is seen, so the orbital period could be twice the value listed. The predicted times do not change.
- No claim of discovery or priority is made. If you observe one of these, the file `PREDICTIONS.md` at this commit is the comparison.

## Data

TESS data are public domain (NASA). ZTF, NEOWISE and SuperWASP are used under their own terms.

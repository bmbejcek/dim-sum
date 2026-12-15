# dim-sum

Predicted eclipses of candidate eclipsing binary stars, published before they happen so anyone can check them afterward.

Stars: TIC 219095442, TIC 233061142, TIC 193579687, TIC 313451588 (published 2026-11-28 UTC); TIC 86378094, TIC 400006537 (added 2026-12-01 UTC); TIC 149453688 (added 2026-12-02 UTC); TIC 219863759, TIC 356228198, TIC 406518211 (added 2026-12-03 UTC); TIC 165719533, TIC 198178416, TIC 199660944, TIC 160519319, TIC 116162539, TIC 277712246 (added 2026-12-09 UTC); TIC 356920090, TIC 353783699 (added 2026-12-14 UTC). `PREDICTIONS.md` has the times and `predictions.csv` has the same data in machine form. The commit and release times on this repository are the dated record.

## How the times were made

- Eclipse times were measured from public TESS light curves (NASA/MAST): QLP, and TGLC for TIC 356228198, TIC 406518211, TIC 165719533, TIC 198178416, TIC 199660944, TIC 160519319, TIC 356920090 and TIC 353783699.
- They were measured twice with separately written procedures. The published times are from the second, which also corrects wrong time stamps that exist in some TESS sectors; the errors cover the difference between the two.
- ZTF helped choose between possible periods. NEOWISE, an infrared survey, sees the same eclipses and was not used to find or tune them.
- TIC 160519319, TIC 116162539 and TIC 277712246 are the exception: NEOWISE does not clearly see their eclipses. ZTF sees them dim at the predicted times, but ZTF also helped choose their periods, so the project does not count it as an independent check for them.

## Please read

- These are **candidates, not confirmed discoveries**. They come from a published machine-flagged list, and a full catalog search is not finished. Gaia DR4 (released 2026-12-02) already knows three of them as binaries: TIC 86378094, TIC 149453688 and TIC 400006537 (see below).
- Nothing here has been approved or reviewed by the AAVSO Variable Star Index (VSX).
- Depths are for the TESS band and may differ in other filters. Depths measured from TGLC light curves may be 8 to 17 percent too deep (independent checks of three faint stars found that).
- TIC 193579687: its eclipse times wander by several minutes, probably because a third star pulls on it, so its error is wide.
- TIC 149453688: a third star shifts its eclipse times by up to half an hour. The times come from a fit of that third star to all measured times, and the error of 10 minutes covers the spread of the fits that agree with them. It has a second eclipse (25 percent deep in TESS, 7 hours long), with its own times in `PREDICTIONS.md`. Two machine transit searches list periods for this star (11.18 days, half of ours, and 4.10 days, the gap between its two eclipses). Gaia DR4 (released 2026-12-02) classifies it as an eclipsing binary, without a period for the eclipses, and lists a poorly constrained orbit of about 1505 days. It is a known variable, not a new one.
- TIC 86378094: Gaia DR4 (released 2026-12-02) lists it as an eclipsing binary with a period of 49.68 days. The TESS eclipses repeat every 17.4438 days. It is a known variable, not a new one.
- TIC 400006537: Gaia DR4 (released 2026-12-02) lists a spectroscopic orbit of 17.828 days for it, which matches the period of its eclipses, so the binary and its period are known. Gaia DR4 does not list it as variable.
- TIC 233061142: Gaia DR4 (released 2026-12-02) gives it the class of a solar-like variable and lists an orbit of 22.47 days. The TESS eclipses repeat every 13.1034 days.
- TIC 219863759: a published machine-made list (Qiang et al. 2025) labels it a rotating variable, and another (SCoPe) lists a period of 21.54 days, about half of ours. Gaia DR4 does not list it as variable. It also has a second, much longer eclipse at phase 0.644 (about 7 percent deep in TESS, about 18 hours long), which is not in the list of times.
- TIC 356228198: a published machine-made list (Qiang et al. 2025) labels it a rotating variable, another (Xu et al. 2022) lists it among variable sources without a type, and Gaia DR4 flags it as variable without a class. The last eclipse in the data used here is from July 2022, so its times assume that the period has not changed since.
- TIC 406518211: a published machine-made list (Qiang et al. 2025) labels it a rotating variable, and Gaia DR4 gives it the class of a solar-like variable. Its depth differs between TESS sectors in the light curves used (21 to 28 percent).
- TIC 165719533, TIC 198178416 and TIC 199660944: a published machine-made list (Qiang et al. 2025) labels them eclipsing binaries, without periods. Gaia DR4 gives TIC 165719533 and TIC 198178416 the class of a solar-like variable and does not list TIC 199660944 as variable. ZVAR, a machine-made list of candidate periods from ZTF, lists half of our period for TIC 198178416 and a third of it for TIC 199660944.
- TIC 160519319: its eclipses are shallow (about 5 percent in TESS). Gaia DR4 does not list it as variable.
- TIC 116162539: ZVAR lists our period, and a machine transit search (Planodia) lists 12.33 days, close to it. Gaia DR4 marks it as a possible variable, without a class.
- TIC 277712246: a machine transit search (Planodia) lists half of our period. Gaia DR4 flags it as variable, without a class.
- TIC 356920090: Gaia DR4 does not list it as variable. ZVAR lists a third of our period (13.96 days) among its candidates. The star has a second, shallow eclipse (about 2 percent deep in TESS) two thirds of the way through each orbit, which is not in the list of times, and nothing at one third, so the period is the longer one. The two time measurements differ by 6 to 7 minutes for the dates listed, so its error is 8 minutes.
- TIC 353783699: its eclipses are shallow (about 8 percent in TESS) and the star is faint, so its times are less certain. The two time measurements differ by 16 to 18 minutes for the dates listed, so its error is 20 minutes. Gaia DR4 does not list it as variable.
- TIC 356920090 and TIC 353783699: the last eclipses in the TESS data used here are from the summer of 2022, so the times assume that the periods have not changed since. ZTF data after that date agree with them, within errors of 10 to 25 minutes.
- TIC 313451588, TIC 356228198, TIC 406518211, TIC 160519319 and TIC 353783699: only one kind of eclipse is seen, so the orbital period could be twice the value listed. The predicted times do not change.
- No claim of discovery or priority is made. If you observe one of these, the file `PREDICTIONS.md` at this commit is the comparison.

## Data

TESS data are public domain (NASA). ZTF, NEOWISE and SuperWASP are used under their own terms.

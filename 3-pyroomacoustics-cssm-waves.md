Title: Fix CSSM and WAVES using the covariance of the wrong frequency band
Repository: LCAV/pyroomacoustics, into master
Branch: fix/cssm-waves-band-mismatch

---

`CSSM` and `WAVES` leave out the frequency bands whose initial spectrum has fewer than `num_src` peaks. They remove these bands from `freq_bins`, but not from `C_hat`. After the first band that is left out, every band is combined with the covariance matrix of another band.

Example with two white noise sources at 61 and 137 degrees and the array of `tests/doa/test_doa.py`, where 4 of 55 bands are left out:

| | master | this PR |
|---|---|---|
| CSSM | 49, 321 | 61, 138 |
| WAVES | 49, 321 | 61, 138 |

With another random seed, master finds 59 and 140 degrees, so the error is not always this large. Nothing changes when no band is left out, for example with a single source.

The same rows are now removed from `C_hat`.

The two new tests use sources at 61 and 100 degrees and check that some bands are left out. Both fail on master. All of `tests/doa/test_doa.py` passes with the fix.

#491 proposed the same fix for these two classes and was closed without a comment. If there was a reason not to change this, please close this one too.

Assisted by Claude Code

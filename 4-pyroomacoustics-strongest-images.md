Title: Fix SoundSource.set_ordering("strongest")
Repository: LCAV/pyroomacoustics, into master
Branch: fix/soundsource-strongest-ordering

---

`SoundSource.set_ordering("strongest", ref_point)` always fails after the image source model has run:

```python
room.image_source_model()
room.sources[0].set_ordering("strongest", ref_point=mic)
# ValueError: Invalid norm order for matrices.
```

`np.linalg.norm(self.damping, 0)` passes 0 as the order of the norm, not as the axis. `damping` has shape `(n_bands, n_images)`, and NumPy has no such norm for matrices.

With only that fixed, the order would still be reversed, because `argsort` puts the weakest image first. `source[:4]` would return the four weakest images. The strength is now sorted from strongest to weakest.

I also fixed integer indices for the `"nearest"` and `"strongest"` orderings: `source[0]` raised an `IndexError`, and now returns the first image source.

The new tests cover one and several frequency bands, a case where the strongest image is not the nearest, and integer indices. They fail on master. I ran them together with `tests/test_rake_filters.py` and `tests/test_build_rir.py`.

Assisted by Claude Code

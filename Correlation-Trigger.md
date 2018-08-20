Now: (gently windowed data) corr (tightly windowed old buffers at various pitches + windowed step)

Later: (gently windowed data with 1-frame steep left window)...

New data is windowed by segment size (for sliding around).

Each contribution to old buffer is windowed by pitch, and normalized by amplitude, not accumulated power. So long-period bass contributes disproportionately to cross-correlation.

TODO explain
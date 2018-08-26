Setup:
- buffer = `[0...]` (tightly windowed old data at various pitches)
- _data_window = `gaussian(N, std=halfN / sqrt(trigger subsampling))`
- `_data_window[:mid] = min(←, left half of Hann window, left-padded for size)`


Trigger:
- Get data at point, gently window data (_data_window).
- Correlate with (buffer + windowed step).
- Find peak.

After trigger:
- Get new data around peak.
- buffer = blend(buffer, data * window(width ∝ pitch)

## Design

Contributions to history buffer are tightly windowed (to remain nearly in-phase despite pitch changes). Consequently, when performing correlation, new data is gently windowed so it can slide past the history buffer.

Each contribution to buffer is windowed by pitch and normalized by amplitude, not accumulated power. So long-period bass contributes disproportionately to cross-correlation. (Though AFAIK this does not cause issues in practice.)

## Future Improvements

Data should be left-windowed with a 1-frame half-cosine (Hann) taper, to prevent lagging (correlating with data 1+ frames old).

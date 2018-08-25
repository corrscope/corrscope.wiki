Setup:
- buffer = [0...] (tightly windowed old data at various pitches)

Trigger:
- Get data at point, gently window data. (TODO:
- Correlate with (buffer + windowed step).
- Find peak.

After trigger:
- Get new data around peak.
- buffer = blend(buffer, data windowed according to pitch)

## Design

Contributions to history buffer are tightly windowed (to remain nearly in-phase despite pitch changes). Consequently, when performing correlation, new data is gently windowed for sliding past history buffer.

Each contribution to buffer is windowed by pitch and normalized by amplitude, not accumulated power. So long-period bass contributes disproportionately to cross-correlation.

## Future Improvements

Data should be left-windowed with a 1-frame half-cosine (Hann) taper, to prevent lagging (correlating with data 1+ frames old).

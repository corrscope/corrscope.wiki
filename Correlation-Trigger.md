Setup:
- buffer = `[0...]` (tightly windowed old data at various pitches)

Trigger:
- Get data at point, gently window data.
- Correlate with (buffer + windowed step).
- Find peak.

After trigger:
- Get new data around peak.
- buffer = blend(buffer, data * window(width ∝ pitch)

## Design

Contributions to history buffer are tightly windowed (to remain nearly in-phase despite pitch changes). Consequently, when performing correlation, new data is gently windowed so it can slide past the history buffer.

Each contribution to buffer is windowed by pitch and normalized by amplitude, not accumulated power. So long-period bass contributes disproportionately to cross-correlation. (Though AFAIK this does not cause issues in practice.)

## Data Windowing

Input data is multiplied by min(global window, local window).

- Global window: Has a flat right (future) half, and a Hann cosine left-taper with a duration of 1 frame.
- Local window: Centered around the current time.
    - Width proportional to the signal's estimated period (wider for low notes)
    - Rectangular center (`diameter*period` wide), surrounded by 2 half-cosine tapers (each `falloff*period` wide).
    - `trigger.trigger_falloff = (diameter, falloff)`
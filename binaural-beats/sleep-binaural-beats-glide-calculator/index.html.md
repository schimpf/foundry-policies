# Sleep Binaural Beats Glide Calculator by Band

> A binaural beats sleep glide from 12 Hz to 3 Hz: how many minutes it spends in alpha, theta and delta, and the beat at any point in time.

- Web: https://apps.schimpf.es/binaural-beats/sleep-binaural-beats-glide-calculator/
- App: Orb: Binaural Beats Generator, https://apps.schimpf.es/binaural-beats/index.md
## How the glide is worked out

In the Binaural Beats app, a journey step can glide the beat from a start value to an end value. The glide is geometric, meaning even steps on a log scale. Gliding from 12 to 6 Hz takes as long as gliding from 6 to 3 Hz. The beat at a point in the step is:

beat = start × (end ÷ start) ^ (minutes elapsed ÷ step length)

If start and end are equal, the beat holds.

The calculator splits the glide at the app's band edges: delta below 4 Hz, theta below 8, alpha below 12, beta below 30, gamma from 30. The time in each band is the share of the log distance inside that band, times the step length.

## Worked example

This is the Wind Down idea from the app, as a single 30-minute glide from 12 Hz to 3 Hz, such as for binaural beats sleep.

- 12 Hz is the start. By the app's cut-offs this is beta, and the beat drops into alpha right away.
- Alpha (12 down to 8 Hz): 8.8 minutes
- Theta (8 down to 4 Hz): 15 minutes
- Delta (4 down to 3 Hz): 6.2 minutes

The halfway beat is the geometric mean, 12 × (3 ÷ 12) ^ 0.5 = 6 Hz. A straight line would give 7.5 Hz, so the log glide drops faster at the start and slower at the end.

## What the calculator leaves out

- Several steps. The app chains steps, each with its own beat range, carrier and length. The built-in Wind Down uses three: 12 to 6 Hz in 15 minutes, 6 to 3 Hz in 10 minutes, then 3 Hz held for 5.
- The time after the last step. The app holds the end values until the session length is reached.
- The sound. Carrier tone, beat type, noise and volume are set in the app, and a chart there plots the beat over the whole session.
- Fades. Each session fades in over 10 seconds and fades out at the end.

The band names are labels and promise no particular feeling. Evidence for binaural beats is mixed.

An interactive calculator is on the web page: https://apps.schimpf.es/binaural-beats/sleep-binaural-beats-glide-calculator/

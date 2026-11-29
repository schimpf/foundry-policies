# Binaural Beats WAV File Size Calculator

> How big is a binaural beats WAV export? See the size in MB for 5, 10 and 30 minutes or the full session, at 44.1 kHz, 16-bit stereo.

- Web: https://apps.schimpf.es/binaural-beats/binaural-beats-wav-file-size-calculator/
- App: Orb: Binaural Beats Generator, https://apps.schimpf.es/binaural-beats/index.md
## How the size is worked out

A WAV file stores every sample without compression. The Binaural Beats app renders a binaural beats generator session offline as 44.1 kHz, 16-bit stereo audio. That gives a fixed data rate:

- 44,100 samples per second
- 2 channels (left and right)
- 2 bytes per sample (16 bits)

So one second takes 44,100 × 2 × 2 = 176,400 bytes. The file adds a 44-byte header. The calculator shows megabytes as bytes divided by 1,000,000.

The app also caps the export at the session length. If a session runs 20 minutes and you ask for the first 30, you get 20.

## Worked example

Take the Deep Sleep preset, a 45-minute session with pink noise:

- 45 minutes = 2,700 seconds
- 2,700 × 176,400 = 476,280,000 bytes
- plus 44 header bytes = 476.28 MB

The export choices for that session are the first 5, 10 or 30 minutes, or all 45:

| Export | Size |
|---|---|
| First 5 minutes | 52.92 MB |
| First 10 minutes | 105.84 MB |
| First 30 minutes | 317.52 MB |
| Full 45 minutes | 476.28 MB |

A session with no time limit offers only 5, 10 and 30 minutes, because there is no full length to render.

## Why the size does not depend on the beat

Binaural beats, monaural beats and isochronic tones all produce the same number of samples. The beat rate, the carrier tone and the noise type change the sound and leave the byte count the same. A 90-minute file is 952.56 MB whether the beat is 2 Hz or 40 Hz.

## What the calculator leaves out

- The fade in and fade out. The app fades the first and last 10 seconds (or half the length of a very short export), and they sit inside the length you choose.
- The sound itself. The app renders the exact preset, including journey steps that glide the beat from one rate to another, with the tone and noise volumes you set.
- The save location. The app asks you to pick the folder with the system file picker and shows progress while it renders.

Long sessions need storage on your phone. A full 90-minute export takes just under 1 GB.

An interactive calculator is on the web page: https://apps.schimpf.es/binaural-beats/binaural-beats-wav-file-size-calculator/

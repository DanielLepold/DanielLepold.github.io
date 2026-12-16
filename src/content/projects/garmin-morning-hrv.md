---
title: 'A morning HRV recovery check with a Garmin watch and a chest strap'
short: Morning HRV from a Garmin and a chest strap
summary: A six-minute seated recording after waking, read beat by beat from the .fit file. The tool corrects artefacts, computes RMSSD and a Poincaré plot, and compares the morning with your own normal range to suggest how hard to train. Every threshold comes from a published study.
context: Sport science · personal project
year: '2026'
order: 5
featured: true
area: Sport science
illustration: hrv
tags: [Python, Garmin FIT SDK, NeuroKit2, HRV, Poincaré plot, Matplotlib]
repo: https://github.com/DanielLepold/garmin-fit-parser
article: https://medium.com/@daniel.lepold/a-free-recovery-check-at-home-morning-hrv-with-a-garmin-and-a-chest-strap-e1f4a0a82dd3
role: Method, implementation and write-up
metrics:
  - { value: '6 min', label: 'seated chest-strap recording after waking' }
  - { value: '≤ 5 %', label: 'corrected beats before a recording is rejected' }
  - { value: '± 0.5 SD', label: 'personal normal range from the previous 28 days' }
  - { value: '15', label: 'published studies behind the thresholds' }
---

## The problem

Most studies that guide training with heart rate variability (HRV) measured in the morning, with a chest strap. Garmin measures overnight, at the wrist, and shows only a summary number. If you want to apply the rules from those studies, it makes sense to measure the way they did.

Many runners already own what this needs. With **Log HRV** switched on, a Garmin watch writes every beat a paired chest strap sends into the activity file. The optical wrist sensor does not, so the strap is required. With it, the raw beat-to-beat (RR) intervals are yours to analyse.

## The protocol

Right after waking, before coffee and before the phone: put on the strap, sit down, start an ordinary indoor activity on the watch and breathe normally for about six and a half minutes. The tool skips the first minute, while heart rate settles, and analyses the next five.

Five minutes is the standard short-term HRV recording (Task Force, 1996). One minute of settling is enough for lnRMSSD to stabilise (Flatt & Esco, 2016; Krejčí et al., 2018). Both studies measured lying down, so for a seated recording this is an extrapolation, and the write-up says so.

## Pipeline

| Step | Method |
| --- | --- |
| Input | `.fit` file from Garmin Connect, exported or downloaded through the API (2FA, cached tokens) |
| Range filter | Drop RR values outside 300–2000 ms, including the 5000 ms placeholders Garmin writes when the strap loses contact |
| Artefact correction | Beat classification and correction (Lipponen & Tarvainen, 2019), as implemented in NeuroKit2 |
| Quality gate | Reject the recording above 5 % corrected beats or below 240 s of usable data |
| Metrics | Mean HR, RMSSD, lnRMSSD, SDNN, Poincaré SD1 and SD2 (Brennan et al., 2001) |
| Trend | 7-day rolling mean of lnRMSSD, at least 3 mornings a week (Plews et al., 2014) |
| Decision | Today and the 7-day mean against a personal band: mean ± 0.5 SD of the previous 28 days (Nuuttila et al., 2022) |

## Why cleaning matters

<figure class="narrow">
  <img src="/projects/morning-hrv/poincare-artefacts.webp" alt="Poincaré plot of a five-minute recording with three faulty beats highlighted far from the main cloud" width="860" height="873" loading="lazy" />
  <figcaption>Synthetic recording with three faulty beats (orange). The numbers are computed after correction.</figcaption>
</figure>

RMSSD is built from the differences between consecutive beats, so one missed beat creates two large differences. In the example above, three faulty beats out of about 280 raise RMSSD from 44 ms to 75 ms; after correction it is back to 44 ms. In my own first test recording, five flagged beats out of 322 had doubled it.

## Reading the Poincaré plot

<figure>
  <img src="/projects/morning-hrv/poincare-rested-vs-tired.webp" alt="Two Poincaré plots side by side: a wide ellipse on a rested morning and a small round cloud on a tired morning" width="1546" height="827" loading="lazy" />
  <figcaption>Two synthetic mornings on the same axes. Position shows heart rate, width shows beat-to-beat variability.</figcaption>
</figure>

Each RR interval is plotted against the next one. The width of the ellipse across the identity line is SD1 (beat-to-beat changes), its length along the line is SD2 (slower changes). SD1 is exactly RMSSD / √2, so the plot adds no new information to the decision. What it adds is a quality check you can see at a glance: faulty beats sit far from the cloud, and a recording in which you moved looks smeared. The axes are fixed, so plots from different days compare side by side.

## From one morning to a decision

<figure>
  <img src="/projects/morning-hrv/trend-example.webp" alt="Eight weeks of lnRMSSD values with a 7-day rolling mean and a shaded personal normal range" width="1546" height="750" loading="lazy" />
  <figcaption>Eight synthetic weeks. Dots are mornings (red: below the band), the line is the 7-day mean, the band is the normal range of the previous four weeks.</figcaption>
</figure>

Each morning's lnRMSSD and the 7-day mean are compared with the personal band (Kiviniemi et al., 2007; Plews et al., 2012, 2013):

- **Both below the band:** rest, or very easy work.
- **The 7-day mean below:** easy only.
- **Only this morning below:** easy, no intervals.
- **Both within the band:** train as planned.

A 7-day mean above the band never upgrades a day. During heavy training, rising HRV can come with overreaching (Le Meur et al., 2013), so the tool adds a warning instead.

```
2026-12-17  accepted  beats 278  artefacts 0.0%
  mean HR 55.8 bpm  RMSSD 43.8 ms  lnRMSSD 3.78  SDNN 44.9 ms
  SD1 31.0 ms  SD2 55.5 ms  SD1/SD2 0.56
  7-day lnRMSSD 3.75 (n=7)  baseline 3.72 (n=26)  band 3.65-3.79
  Train as planned.
```

## Limitations

The rules come from group studies; only the band adapts to the individual. The 240-second minimum and the 5 % artefact limit are practical choices, not results from a study. The tool has been tested on synthetic data and my own recordings, not validated in a study. It is a training aid, not a medical device, and all data stays on your own machine.

## Also in the repository

The same project started as a training dashboard: it downloads activities from Garmin Connect, decodes **VO₂ max** straight from the raw `.fit` files (message 140), and plots it with distance and heart rate on a multi-panel chart. That part has its [own article](https://medium.com/@daniel.lepold/visualise-your-precise-vo%E2%82%82-max-from-garmin-data-in-python-2d76e50e437c).

<small>The full method, protocol and the 15 references are in the <a href="https://medium.com/@daniel.lepold/a-free-recovery-check-at-home-morning-hrv-with-a-garmin-and-a-chest-strap-e1f4a0a82dd3" target="_blank" rel="noopener">Medium article</a>. All figures are made from synthetic data.</small>

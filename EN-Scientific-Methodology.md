[← Wiki Home](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki) · **English** | [فارسی](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki/FA-Scientific-Methodology) · [Open application](https://persianmusicscales.github.io/Persian-Music-Scales-App/)

---

# Scientific methodology and model boundaries

This Wiki summarizes the **implemented software model**, not a new musicological claim. Exact computational inputs remain in the [published dataset](https://persianmusicscales.github.io/Persian-Music-Scales-App/data/persian-scales.json).

## Octave and circular mapping

The application maps an octave (1200 cents) to a 360-degree circle:

```text
angle (degrees) = cents × 360 / 1200
```

A 100-cent interval therefore corresponds to 30°, 150 cents to 45°, and a single 50-cent display step to 15°. The 24 positions form a consistent visualization and transposition coordinate system.

## Pitch sets and transposition

Each model records seven cumulative offsets and consecutive intervals. Rotation changes the reference position while preserving the internal step sequence. The circle can show **equivalent modeled intervals under transposition**; it does not prove that every resulting key has the same idiomatic melodic practice.

## Koron, sori and staff notation

The app uses ±50-cent computational offsets for its koron and sori labels. Staff notation is calculated from the chosen seven-note pitch collection and current rotation. Because the app permits 24 tonic positions, some resulting spellings or mixed accidentals are theoretical rather than documented traditional key signatures.

Read the [staff-notation methodological notes](https://github.com/PersianMusicScales/Persian-Music-Scales-App/blob/main/docs/dynamic-persian-notation.md) before interpreting uncommon notation.

## Modal identity and annotated functions

A pitch set is only one component of a *dastgāh*. Interpreting *shāhed*, *finalis*, *forud*, characteristic gestures, *gusheh* networks, and possible intonational flexibility requires context. Where labels are provisional, the interface and scholarly documentation make their uncertainty explicit. Mahur and Rast-Panjgah may share a computational pitch collection while remaining distinct modal identities.

## Audio interpretation

The analyzer ranks hypotheses using predominant-melody estimates and pitch-class evidence. A close numerical fit is not proof of a *dastgāh*. Accompaniment, ornaments, ambiguous tonics, tuning variability, and limited excerpts can affect the ordering.

## Reproducibility and scholarly sources

- [Visualization methodology](https://persianmusicscales.github.io/Persian-Music-Scales-App/reference/methodology.html)
- [Audio-analysis methodology](https://persianmusicscales.github.io/Persian-Music-Scales-App/reference/audio-analysis.html)
- [Sources and provenance](https://persianmusicscales.github.io/Persian-Music-Scales-App/reference/sources.html)
- [Dataset description](https://persianmusicscales.github.io/Persian-Music-Scales-App/reference/dataset.html)
- [Dataset JSON](https://persianmusicscales.github.io/Persian-Music-Scales-App/data/persian-scales.json)

For precise cent, angular, and interval claims, cite the **software model and its dataset**. For broader modal-history claims, use appropriate scholarly literature in addition to the application.

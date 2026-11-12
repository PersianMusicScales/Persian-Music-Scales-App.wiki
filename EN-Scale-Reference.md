[← Wiki Home](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki) · **English** | [فارسی](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki/FA-Scale-Reference) · [Open application](https://persianmusicscales.github.io/Persian-Music-Scales-App/)

---

# Scale reference and numerical models

The table below documents the **implemented seven-note educational pitch collections**, measured in **cents above the model's selected tonic**. It is an overview of published data, not a claim that each pattern fully describes the named *dastgāh*.

| Collection | Persian | Cumulative pitch positions (cents) |
| --- | --- | --- |
| Shur | شور | 0, 150, 300, 500, 700, 800, 1000 |
| Nava | نوا | 0, 200, 300, 500, 700, 850, 1000 |
| Segah | سه‌گاه | 0, 200, 350, 500, 700, 850, 1000 |
| Homayoun | همایون | 0, 150, 400, 500, 700, 800, 1000 |
| Esfahan | اصفهان | 0, 200, 300, 500, 700, 850, 1100 |
| Chahargah | چهارگاه | 0, 150, 400, 500, 700, 850, 1100 |
| Mahur | ماهور | 0, 200, 400, 500, 700, 900, 1100 |
| Rast-Panjgah | راست‌پنجگاه | 0, 200, 400, 500, 700, 900, 1100 |

The corresponding step intervals include the final step back to 1200 cents (one octave), so they sum to 1200 cents. The JSON file also includes 0–360-degree circle positions as `anglesDegrees`.

## Why do Mahur and Rast-Panjgah share values?

They share an educational pitch collection **but are not asserted to be the same modal system**. Their melodic functions and *forud* differ. The application can distinguish their modal identities while drawing from the same seven-note numerical array.

## What about Natural Minor?

The app includes **Natural Minor** as a comparison mode; it is not listed as a Persian modal collection in the reference JSON dataset above.

## Transposition and notation

The 24-position circle divides an octave into 24 equal steps of 50 cents, giving 15° per step. Rotating the collection changes its modeled tonic and note spelling, not the intervals between degrees. Staff accidentals are **calculated spellings** for the current transposition, which may not have an established traditional key-signature equivalent.

## Data source

The authoritative values are in the [machine-readable JSON dataset](https://persianmusicscales.github.io/Persian-Music-Scales-App/data/persian-scales.json). Its schema specifies `cumulativeCents`, `stepIntervalsCents`, `anglesDegrees`, and the Persian collection names. For the mathematical interpretation see [Visualization Methodology](https://persianmusicscales.github.io/Persian-Music-Scales-App/reference/methodology.html).

**Caution:** A numerical sequence alone does not establish *shāhed*, *finalis*, characteristic passages, intonation practice, or full modal identity.

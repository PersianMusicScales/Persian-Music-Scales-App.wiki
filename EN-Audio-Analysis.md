[← Wiki Home](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki) · **English** | [فارسی](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki/FA-Audio-Analysis) · [Open application](https://persianmusicscales.github.io/Persian-Music-Scales-App/)

---

# Recording and audio analysis

The application provides tools for **exploratory pitch and melody analysis**. They work in the browser and should be regarded as educational candidate matching rather than automatic musicological identification.

## Option A: Upload a recording

1. Open the [main application](https://persianmusicscales.github.io/Persian-Music-Scales-App/).
2. Open the **Analyze a Track or Your Singing** control and choose **Analyze Track**.
3. Select a browser-supported audio file. Wait for it to decode and for the analysis progress to finish.
4. Inspect the predominant-melody sequence and candidate scales/tonics, including alternatives.
5. Compare the suggestion against what you hear, especially characteristic notes and cadences.

For supported formats, the browser's audio decoder determines what can be opened; not every container/codec combination works on every device.

## Option B: Record with a microphone

1. Use the combined analyzer entry and select **Microphone**.
2. Grant microphone permission when the browser asks.
3. Follow the recording control's on-screen instruction to start and end a phrase; the exact gesture can differ by device and version.
4. Let the analyzer finish processing before reviewing the result.

Record a short, clearly pitched phrase in a quiet place. Keep the microphone a modest distance from the source, avoid clipping, and allow clear phrase endings.

## Option C: Built-in example

The app also offers an example track, **Jane Oshagh**, that can be analyzed using the same interface. Loading the example requires access to the hosted audio unless previously cached.

## What happens computationally?

The documented process decodes and normalizes the signal, estimates pitch at multiple time resolutions, considers several candidate notes, follows a relatively coherent predominant melody, reduces unstable ornaments for structural interpretation, and compares a 24-bin pitch-class representation with model/tonic candidates. Interval, phrase-ending, and resolution cues contribute to the ranking.

This is not equivalent to complete transcription, polyphonic source separation, or recognition of every *gusheh*.

## Improve the result

- **Solo voice or instrument:** Prefer a sustained, clearly pitched phrase with distinct endings.
- **Melody over accompaniment:** Favor recordings where the melody is noticeably louder and less masked.
- **Dense ensembles or percussion:** Interpret results cautiously; harmonics and accompaniment can be mistaken for melody.
- **Microtonal performance:** Compare multiple candidate scales rather than trusting the top match alone.
- **Tuning drift:** A live recording may not adhere to an exactly fixed A4 reference.

## Privacy

Recorded and uploaded audio is processed locally in the browser for analysis; the project does not require uploading the recording to a separate analysis server. The homepage uses Google Analytics for visitor traffic reporting, which is separate from the audio-analysis computation. Consult the project's current privacy information and browser permissions.

**Source:** [Audio Analysis Methodology](https://persianmusicscales.github.io/Persian-Music-Scales-App/reference/audio-analysis.html) · [App guide](https://persianmusicscales.github.io/Persian-Music-Scales-App/htmls/guide.html)

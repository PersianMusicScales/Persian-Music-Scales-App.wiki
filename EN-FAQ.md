[← Wiki Home](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki) · **English** | [فارسی](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki/FA-FAQ) · [Open application](https://persianmusicscales.github.io/Persian-Music-Scales-App/)

---

# Frequently asked questions

## Is this a complete representation of the Persian radif?

No. The circle displays simplified educational pitch collections; the full *radif* involves named *gushehs*, melodic grammar, intonation, cadences, and performance context. See [Music theory](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki/EN-Music-Theory).

## Are koron and sori always exactly 50 cents?

Not in performance practice. The app **models** them at ±50 cents within its 24-position visualization grid. Actual intonation is not universally fixed to that grid.

## Why can two different modes display the same notes?

Sharing pitch material does not imply sharing modal identity. Mahur and Rast-Panjgah, for example, share one simplified educational pitch collection while differing in melodic functions and *forud*.

## Why does the analyzer suggest an unexpected scale?

The recording may contain accompaniment, overtones, short ornaments, changing tuning, or an ambiguous tonic. Try a shorter solo phrase with a clear cadence, inspect alternative candidates, and compare against the actual melodic behavior.

## Why does microphone recording not start?

Check HTTPS/localhost, browser permission settings, whether another app holds the microphone, and whether recording is supported by that device. Use the on-screen recording gesture; the desktop and mobile controls may differ. You can also try uploading an audio file.

## Why is there no sound?

Tap **Play Scale** after the page has loaded. Check browser mute settings, volume, audio-output device, and restrictions on autoplay. On some mobile browsers sound is enabled only after explicit user interaction.

## Why doesn't a saved PWA work fully offline?

Some assets, audio examples, or third-party tuner scripts require an earlier successful online fetch. Reconnect, visit the relevant pages, and let the service worker refresh its cache. Offline functionality varies by browser.

## Can I reuse the source code or data in another product?

Do not assume all files share one license. The author's original work is proprietary and generally requires written permission; separately licensed components retain their own terms. Review [Citation and licensing](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki/EN-Citation-and-Licensing) and the repository's current notices before reuse.

## How do I report a bug or security concern?

For ordinary reproducible bugs, use the repository's [Issues](https://github.com/PersianMusicScales/Persian-Music-Scales-App/issues) with browser/device details. For a suspected vulnerability, use [private reporting](https://github.com/PersianMusicScales/Persian-Music-Scales-App/security/advisories/new) and avoid public disclosure of exploit details.

## Where can I see the exact interval values?

Consult the [Scale reference](https://github.com/PersianMusicScales/Persian-Music-Scales-App/wiki/EN-Scale-Reference) or [published JSON dataset](https://persianmusicscales.github.io/Persian-Music-Scales-App/data/persian-scales.json).

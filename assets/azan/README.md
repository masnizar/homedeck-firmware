# Azan recordings

Extra files for HomeDeck. These are not firmware.

When the microSD card has no azan recordings (for example, a new or freshly formatted card), HomeDeck
downloads these files over Wi-Fi. It then converts them on the device to the format its azan player reads:
WAV, 48 kHz stereo, 6 dB quieter.

| File | Used for |
|---|---|
| `adzan.mp3` | the azan at Dzuhur, Ashar, Maghrib and Isya |
| `adzan-fajr.mp3` | the azan at Subuh |
| `imsak.mp3` | imsak in Ramadan |

Source: [slametps/MMM-PrayerTime](https://github.com/slametps/MMM-PrayerTime) (`res/`).
The files are unchanged and are used under the MIT licence; see [LICENSE](LICENSE).
HomeDeck tries this copy first and the original repository second.

# كنز الحروف (Kanz al-Huruf / Letter Treasure)

An Arabic word-connect game for Android. Swipe across the letter wheel to build
words, fill the crossword grid, and cross 800 islands over 20,000 levels.

## Features (v3.0)

- **20,000 levels** grouped into **800 islands** (25 levels each), every island with
  its own generated Arabic name.
- **Daily challenge** — a new deterministic level every day, +15 coins.
- **Login streak** — consecutive-day counter on the home screen.
- **Treasure chest** — completing all 25 levels of an island opens a chest (+50 coins,
  once per island).
- **Bonus words** — valid words outside the grid earn +2 coins each.
- **Hamza/taa-marbuta tolerance** — أ إ آ/ا، ؤ/و، ئ/ي، ى/ي، ة/ه are accepted as
  equivalent when matching words.
- **Island map + islands list** with progress, locks and a pulsing current node.
- **4 original music tracks** (synthesized, no external audio), one per island mood,
  with a persistent sound/mute toggle.
- **Help screen**, hints (25 coins), wheel shuffle, full RTL Arabic UI.
- Polished launcher icon: adaptive icon (Android 8+) + legacy densities + Play 512
  (`store/play-icon-512.png`).

No ads, no in-app purchases.

## Build

Requires a JDK and the Android SDK build-tools (aapt2, d8, zipalign, apksigner).

```bash
./build.sh            # produces wordwheel.apk
VC=3 VN=3.0 ./build.sh
```

`desk/GenTest.java` generates all 20,000 levels off-device and reports failures
(`fail=0` expected). `desk/Preview.java` renders the screens to PNG without a device.
The APK is signed with a **test/debug key** — replace it with a real upload key
before any store submission.

## Credits

- Word list: [Nirah Digital Arabic Fusha Words](https://github.com/nirah-digital/arabic-fusha-words),
  CC BY 4.0.
- Music: synthesized for this game (`desk/music.py`), no external audio.
- Icon and artwork: generated in code (`desk/IconAssets.java`).

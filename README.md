# Sanskrit Word Explorer (ಪದ ಪರಿಚಯ) — app releases

This repository holds only the released Android app. The source is kept privately.

The app helps a Kannada reader study Sumadhva Vijaya word by word: sarga 7 with full grammar,
and sarga 8 with its Sanskrit commentaries, so that the commentaries can be read without a translation.
It works offline.

## Install

1. Open **Releases** on this page on your phone and download `sanskrit-explorer-*.apk`.
2. Open the file. Android asks once to allow "Install unknown apps" for the browser or file manager.

## Updates

Inside the app: **ಹೊಂದಾಣಿಕೆ → ಹೊಸ ಆವೃತ್ತಿ** (a banner on the home page also appears when a newer build exists).
The app reads `version.json` from the latest release here, downloads the APK, checks its SHA-256 and hands it
to Android's installer. Saved progress is kept.

## Credits

- Sutra recitation: Vyoma Sanskrit Pathashala (sanskritfromhome.in), via ashtadhyayi.com open data — free,
  non-commercial use with credit.
- Word forms and sutra-by-sutra derivations: ashtadhyayi.com open data and the Vidyut engine (Ambuda, MIT licence).
- Texts: Sumadhva Vijaya of Narayana Panditacharya with the old commentaries (Bhavaprakashika,
  Padarthadipika, Padarthadipikodbodhika, Mandopakarini).

Generated grammar and meanings in the app are marked as drafts where they have not been checked.

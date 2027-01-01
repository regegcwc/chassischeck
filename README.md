# ChassisCheck

A fast, zero-cost phone browser scanner that identifies cars by **generation** and **chassis code** and estimates rarity in seconds.

Inspired by **Carspot**, built to use alongside any car-logging app. Unofficial and not affiliated with Carspot — specs are AI estimates, and rarity scores differ from the app.

## Features
- **Generation & chassis-code breakdown:** Groups cars by generation and chassis code (for example, `3rd gen • XW30`) instead of guessing a single model year.
- **Hands-free capture:** Shows `Shot captured — you can put your phone down now.` right after snapping.
- **Auto Night Boost:** Automatically brightens dim photos in the browser before scanning.
- **USD ($) / EUR (€) toggle:** Switch displayed prices live with one tap.
- **Turbo model memory:** Remembers whichever free model responds fastest on your phone.
- **Original rarity tiers** (plus a `+1` tier bump for low-volume everyday chassis under `15,000` built and `€50,000`, and a `+1` heritage badge bump):
  - **Street** (`15` pts)
  - **Notable** (`40` pts): under `90,000` built, `€52,000+`, over `215 hp`, or `10+` yrs
  - **Scarce** (`90` pts): under `40,000` built, `€85,000+`, over `320 hp`, or `15+` yrs
  - **Elusive** (`180` pts): under `12,000` built, `€160,000+`, over `420 hp`, or `25+` yrs
  - **Grail** (`360` pts): under `4,000` built, `€275,000+`, over `620 hp`, or `35+` yrs
  - **Unicorn** (`600` pts): under `750` built, over `€550,000`, over `820 hp`, or `50+` yrs

## Quick setup on your phone
1. Open the live scanner link at the top of this repo.
2. Tap **Need a key?** and follow the 1-minute steps to grab a free OpenRouter key (`sk-or-v1-...`).
3. Paste your key into the top box, tap **Save**, and allow camera access.
4. Add it to your home screen via **Share → Add to Home Screen** (Safari) or **three dots → Add to Home screen** (Chrome).

## Privacy
API keys are stored only in your own browser (`localStorage`) and are never saved to this repository.

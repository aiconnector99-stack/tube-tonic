# Tube Tonic

A cozy color sort puzzle. Pour colored liquids between test tubes until every tube holds one color.
Free to play with no ads. See [DESIGN.md](DESIGN.md) for the full plan.

## Play

- **Online:** https://aiconnector99-stack.github.io/tube-tonic/ (published from `main` by GitHub Pages)
- **Locally:** open `index.html` in any browser.

## How to play

Tap a tube to pick it up, then tap another tube to pour. You can pour onto the same color or into an
empty tube, if there is room. Fill every tube with a single color to win.

## Status

**v0.1 — playable core**
- Pouring rules, tube-complete corks, win screen with stars
- Levels generated from the level number (same level for everyone) and checked by a built-in solver,
  so every level is solvable
- Difficulty curve from DESIGN.md: 2 colors at level 1 up to 12 colors and taller tubes after level 200
- Undo (5 per level), restart, "no moves left" detection
- Progress and the level in play are saved on the device
- Pour animation, sounds, vibration, color-blind symbols, quick-pour, light and dark mode

**v0.3 — Android app**
- Capacitor 8 wrapper with app icon, splash screen and portrait lock
- GitHub Actions builds a test APK on every push

**v0.4 — Modes & helpers**
- **Daily Tonic:** one new puzzle per day (harder on weekends, hidden layers on Sundays) with a streak counter
- **Zen:** endless relaxed puzzles with no par and unlimited undo
- **Hint:** shows the next good pour with an arrow (3 free, +1 per day, +1 every 10 levels)
- **Extra tube:** adds one empty tube to the current puzzle (3 free, +1 per day, +1 for every 3-day Daily streak)
- **Hidden layers:** from level 51, some levels show lower layers as "?" until they are uncovered
- **Level map:** chapters of 25 levels with stars; replay any unlocked level

**Next:** the shop (v0.5): Supporter Pack, themes and helper bundles through Google Play.

## Getting the Android app

1. Open the repository's **Actions** tab and pick **Build Android app**.
2. Open the newest run with a green check.
3. Under **Artifacts**, download **tube-tonic-debug-apk** and unzip it.
4. Open the `.apk` on your phone. Allow installs from this source if Android asks, and tap
   **Install anyway** if Play Protect warns about an unknown app.

## Building locally (optional)

Needs Node 22+, JDK 21 and the Android SDK.

```sh
npm install
npm run android          # creates android/ with icons, splash and portrait lock
cd android && ./gradlew assembleDebug
```

`android/` and `www/` are generated and not committed. Icons and splash screens come from `assets/`.

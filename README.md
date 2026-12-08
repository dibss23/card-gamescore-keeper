# Card Game Score Keeper

An installable, iPhone-friendly web app (PWA) for Bray and Rummy.

## Included
- Bray call/result scoring with lower and upper limits:
  - result below call: -3.0
  - exact call: call value
  - call + 1: call + 0.1
  - call + 2: call + 0.2
  - above call + 2: -3.0
- All players remain in every round.
- Round scores are all submitted before winner determination.
- If one or more players reach the target in a round, the highest cumulative score among those players wins; equal highest scores are a tie.
- Rummy manual round-score entry.
- Leaderboard, round history, local save/resume.
- Offline caching after the first successful load.

## Publish it so it can be installed on iPhone
A PWA must be served from an HTTPS website (or localhost for development). These files are the app; they are not yet published to the internet.

Simple route:
1. Create a free account at GitHub if needed.
2. Create a new public repository named `card-game-score-keeper`.
3. Upload all four files in this folder to the repository root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. It will provide an HTTPS address.
7. Open that address in Safari on your iPhone.
8. Tap Share → **Add to Home Screen** → Add.

The app then opens in its own full-screen window from the Home Screen. Scores are stored in that browser on that device; they do not automatically sync to other devices. Avoid clearing Safari website data if you want to keep saved games.

## Notes
- The Rummy mode currently accepts a manual signed whole-number score per player per round because Rummy scoring rules have not yet been specified.
- This is a web app/PWA, not an App Store-native app.

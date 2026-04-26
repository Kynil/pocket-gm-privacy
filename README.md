# Privacy Policy hosting

This folder is the **publishable version** of the Pocket GM privacy policy. Google Play requires a publicly hosted URL — not just an in-app screen — and this is what gets hosted.

## How to ship it (one-time setup, ~10 minutes)

1. Create a new public GitHub repository under your account named **`pocket-gm-privacy`**.
2. Copy the contents of this folder (`index.html` and this `README.md`) into the new repo's root.
3. Commit and push to the `main` branch.
4. In the new repo's settings → **Pages** → set Source = `Deploy from a branch`, Branch = `main`, Folder = `/ (root)`. Save.
5. Wait ~2 minutes for the first deploy. The page will live at:

   ```
   https://<your-github-username>.github.io/pocket-gm-privacy/
   ```

   With the username `kynil`, that's `https://kynil.github.io/pocket-gm-privacy/` — the URL hardcoded in the app at `src/services/Links.ts`.

6. Open the URL in a browser and verify it loads.

## If your GitHub username isn't `kynil`

Update **two** places:

- This file's link above (cosmetic)
- `src/services/Links.ts` → `PRIVACY_POLICY_URL` constant in the main app repo

Then `npm run build && npx cap sync android` to push the change into the Android wrapper.

## When the policy changes

Edit `index.html`, bump the "Effective" date in the header, push to the `pocket-gm-privacy` repo. The URL stays the same; the content updates within a couple of minutes.

The same URL also goes in the Google Play Console listing under **App content → Privacy policy**.

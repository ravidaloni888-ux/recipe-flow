# Recipe Flow

Recipe Flow turns a recipe into a time-saving cooking plan. Instead of working through steps one by one, it shows which steps run at the same time (for example: make the custard while the dough chills).

## What's in this repo

| Folder | Contents |
|---|---|
| `app/index.html` | The web app: one self-contained HTML file (responsive, light and dark theme). |
| `design/` | The design screens (mobile and desktop) as Design canvas files: `canvas.json` plus one `.dc.html` per screen. |
| `data/recipe-ideas.json` | Eight recipe ideas: six from [veggie-einhorn.de](https://veggie-einhorn.de/), each with a link to the original recipe, plus vegan baguettes and vegan garlic butter. |

## Features

- Add a recipe from text, a photo, a PDF or a link
- QR codes: "Scan a QR code" in the "Photo / QR" tab opens a live camera that recognises a QR code as soon as it points at one, with a frame around it. A link goes into the Link tab, any other text into the Text tab, a Recipe Flow share code opens its recipe. Where a browser allows no live camera (often inside other apps), a photo of the QR code is read instead
- Add a packaged product the same way (link to its page, label text or photo): the app works out a homemade recipe from the label and marks each amount as on the label, calculated or an estimate
- Planner for one cook: active work never overlaps, hands-free steps (baking, chilling, simmering) run alongside
- Step list with check-off and progress, plus a swimlane flow chart ("your hands" vs. "runs by itself")
- Ingredients with estimated cost per serving, equipment with icons, calories per serving
- Recipe collection with search and sorting, total time saved
- Share a recipe: the QR button on the dish picture shows a QR code (also as a link or a PNG to print). It opens the recipe for anyone, without an account: recipe ideas get a short link, your own recipes carry the whole recipe in the link itself, because saved recipes are private
- Cooking assistant chat that knows the recipe and your current step
- Photos of the recipe ideas (`app/media/dishes/<recipe id>.jpg`, listed in `PHOTOS` in `app/index.html`), made with the image model Z-Image-Turbo (Apache 2.0). Every other recipe gets a drawn dish illustration. Basil and tomato theme

## Live version

https://ravidaloni888-ux.github.io/recipe-flow/

## Running it

The app was built as a Claude artifact. Recipe analysis and the cooking assistant use Claude, and the collection is stored in the artifact's database.

Served as a normal web page (GitHub Pages, or `app/index.html` on any web server), the app still runs, but:

- recipes are only saved in that browser (localStorage)
- recipe analysis and the assistant are switched off, because they need Claude
- the recipe ideas are loaded from `data/recipe-ideas.json` when the app is served from this repository (for example on GitHub Pages)

## Google login (live version)

The live version can save recipes to a Google account through Firebase (Authentication + Cloud Firestore, no-cost Spark plan).

1. Create a Firebase project and register a web app.
2. Authentication: enable the Google sign-in provider and add `ravidaloni888-ux.github.io` under Settings > Authorized domains.
3. Firestore: create a database and publish the rules from `firestore.rules` (each person can only read and write their own recipes).
4. Put the web app's config into `app/firebase-config.js`:

```js
window.RF_FIREBASE = { apiKey: "…", authDomain: "…", projectId: "…", appId: "…" };
```

Without that file the app runs as before and saves in the browser only. Recipes saved in the browser are moved into the account at the first sign-in.

### Reading recipes on the live version (Gemini)

The live version reads recipes from a link, text, photo or PDF with Gemini through Firebase AI Logic (Gemini Developer API, no-cost Spark plan). Products work too, except by name alone, because Gemini only opens links here and does not search the web. No sign-in is needed to convert a recipe: without one, the recipe stays in memory only and is gone after closing or reloading the page (signing in while it is open saves it to the account). The same model answers the cooking assistant, for signed-in visitors only, because the free daily limit is shared by everyone. Turn it on in the Firebase console under AI Services > AI Logic > Get started > Gemini Developer API. If App Check is enforced for AI Logic, every request without a valid App Check token is refused (HTTP 401). Create a score-based reCAPTCHA Enterprise web key for `ravidaloni888-ux.github.io`, register it for the web app under Security > App Check, and add it to `app/firebase-config.js` as `recaptchaKey` together with `recaptchaEnterprise: true`.

## Credits

Recipe ideas are based on recipes from [veggie-einhorn.de](https://veggie-einhorn.de/), except the baguettes and the garlic butter. Steps are rewritten in English; amounts come from the originals. Prices and calories are estimates.

QR codes in photos are read with the browser's own BarcodeDetector where it exists (Android), otherwise with [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 3.1.9 (MIT, in `app/vendor/zxing/`), which also reads blurry, tilted phone photos; [jsQR](https://github.com/cozmo/jsQR) 1.4.0 (Apache-2.0, in `app/vendor/`) is the last fallback. A photographed Recipe Flow share code opens the recipe directly. Share QR codes are made with [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 2.0.4 (MIT, in `app/vendor/`).

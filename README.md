# DatePe — Profile Photo Analyzer

A Profile Photo Analyzer for a dating app. A user uploads one profile photo and the
tool gives: a **suitability verdict**, a **likeability rating out of 10**, the
**reasons** for that score, and **how to improve** the photo. Bonus mode rates 3
photos and orders them most-likeable first.

Everything runs **in the browser, on-device** — the photo never leaves the user's
machine.

## Run it
Open `index.html` in a browser (Chrome/Edge). Drag in a photo. That's it — no install.
(First run needs internet so the face model can download; without internet it falls
back to pixel-only analysis.)

## How the scoring works (short)
It does **not** just ask an AI to rate a person. It **measures photo signals** and
applies a **transparent weighted rubric** (in `computeScore()`):

| Factor | Weight |
|---|---|
| Face visibility & clarity | 25 |
| Face size & framing | 15 |
| Lighting & exposure | 18 |
| Sharpness (not blurry) | 15 |
| Resolution & dimensions | 8 |
| Composition & centering | 9 |
| Background (clean vs busy) | 10 |

Plus flags/caps: no face → "object, not a person" (capped low); group photo → capped;
blurry → capped; eyes covered/sunglasses → penalty; genuine smile → small bonus; and
an **authenticity check** that flags images that look like a drawing, cartoon,
screenshot or graphic rather than a real photo.

- **Face detection, not face recognition.** The model only locates a face and checks
  eyes/expression — it never identifies anyone.
- **Fairness:** rates photo quality & presentation only — never a person's looks,
  gender, age, skin tone or background.

## Tech
Single-page app — HTML + CSS + vanilla JavaScript. Pixel math for lighting, blur,
resolution, background and authenticity; [face-api.js] for face location/landmarks/
expression. No backend, login or database needed.

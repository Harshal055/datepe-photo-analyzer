# Write-up notes — READ THIS FIRST

The assignment is strict about one thing: **the final write-up must be in your own
words, with NO AI tool.** So this file is **not** a write-up to submit. It is a set
of plain facts and talking points about how your tool actually works, so that YOU
can write the 1–2 page document yourself and defend it in the call.

Write it in simple English. They said they will not judge grammar. Just explain
what you did and why.

---

## Cover these 4 things (the marks come from here)

### 1. How the scoring logic works
Facts to put in your own words:
- The tool does **not** just ask an AI to rate the person. It **measures the photo**
  and then applies **my own scoring rules**.
- I measure 7 factors and give each a weight (the weights add up to 100):
  - Face visibility & clarity — 25
  - Face size & framing — 15
  - Lighting & exposure — 18
  - Sharpness / not blurry — 15
  - Resolution & dimensions — 8
  - Composition & centering — 9
  - Background (clean vs busy) — 10
- Face gets the most weight because on a dating app the face is the first impression.
- Each factor becomes a 0–100% score, I multiply by its weight, add them up, and
  that gives a score out of 10.
- On top of that there are **flags** that adjust or cap the score: no face → capped
  very low (not suitable); group photo (more than one face) → capped around 6 because
  it's a poor MAIN photo; very blurry → capped; eyes closed/covered (sunglasses) →
  penalty; genuine smile → small bonus.

### 2. What research shaped the scoring
Say in your own words what you based your factors on. Common, well-known findings
about dating photos (verify and phrase yourself):
- A clearly visible face and eye contact matter most.
- Good, soft, natural lighting beats dark or harsh light.
- A genuine smile reads as more approachable.
- Solo photos work better than group shots for the main picture.
- Sunglasses / covered faces hurt because people want to see your eyes.
- Sharp, decent-resolution, not-too-distant framing performs better.
- A clean background keeps attention on you.
→ I turned each of these into a measurable signal in the code.

### 3. The architecture (how it's built)
Facts:
- It is a **single-page web app** (one `index.html` — HTML + CSS + JavaScript).
- **Everything runs in the browser, on the user's device.** The photo never leaves
  the device — good for privacy, which matters a lot for a dating app.
- Two kinds of analysis:
  1. **Plain pixel math (my own code, no AI):** brightness, contrast, blur
     (variance of the Laplacian), resolution, and background busyness (edge
     strength outside the face area).
  2. **A face-detection model (face-api.js):** only used to find WHERE a face is,
     how big it is, whether there's one face or many, and whether eyes/expression
     are visible. **It is face DETECTION, not face RECOGNITION** — it never tries
     to identify who the person is.
- The two are **combined by my own rubric** in one function, `computeScore()`.
  (In the call they may ask you to change a weight live — that function is where
  you do it, e.g. change `lighting: 18` to `22`.)
- If the face model fails to load (e.g. no internet), the tool **falls back**
  gracefully to pixel-only analysis and tells the user.
- Why no separate backend/database: the assignment said login/DB/deployment aren't
  needed, and keeping analysis on-device is faster and more private. (Be ready to
  say how you'd add a backend if DatePe wanted server-side moderation at scale.)

### 4. How you used AI tools while building
Be honest and specific — this is what they most want to see. In your own words:
- Which AI tool(s) you used (Claude Code, etc.).
- How you planned and prompted it.
- What it got wrong and how you **reviewed and fixed** it.
- Which decisions (the weights, the caps, the fallback) were **yours**, not the AI's.
- One concrete example of a prompt you wrote and a change you made after reviewing.

---

## Fairness paragraph (must be included)
Explain, in your own words:
- The score is about **photo quality and presentation only**, never the person's
  looks, gender, age, skin tone, or background.
- No face recognition, no identity, no demographic guessing.
- The signals (brightness, blur, framing, one-vs-many faces) apply the same way to
  everyone, so the score doesn't depend on who is in the photo.

---

## Things to be ready to defend in the call
- Why face = 25 and resolution = 8 (importance order).
- Why a group photo is capped (it's a bad *main* photo, not a bad photo).
- The blur method (Laplacian variance): low variance = few sharp edges = blurry.
- What you'd change if you had more time (e.g. real smile/gaze model, a proper
  background-segmentation model, a server-side safety/moderation check).

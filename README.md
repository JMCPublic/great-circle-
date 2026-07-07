# Great Circle

Point your phones at each other — from across a park or across the planet.

Two people, two phones, one shared session. Each phone shows a split screen:
your partner's compass on top, yours below. Each compass shows what that
person is facing and the heading they need. When both hit green, your phones'
top edges are pointing at each other along the great-circle path between you
— the "straight ahead, never turn the steering wheel" line an aircraft
would fly.

Built by Michael Camidge with Claude, July 2026.

## The two modes

- **Face to face** — each person's target is the GPS bearing to the other.
  Both green = nose to nose along the shortest path.
- **About face** — both targets flipped 180°. Back to back, you are still
  facing each other the long way round the Earth. The distance readout
  switches to the long-way distance to match.

## Files

- `index.html` — the entire app. No build step, no dependencies to install.

## Getting it live (GitHub Pages)

1. Create a public repo on GitHub (e.g. `great-circle`).
2. Upload `index.html` to it.
3. Repo Settings → Pages → Source: "Deploy from a branch",
   branch `main`, folder `/ (root)` → Save.
4. After a minute or two the app is live at
   `https://YOURUSERNAME.github.io/great-circle/`

Sensors (compass + GPS) only work over HTTPS, which Pages provides.
Opening the file directly from disk will NOT grant compass access —
always test from the live URL.

## Wiring up Firebase (needed for two-phone sessions)

Solo test mode works with no setup at all. For real sessions:

1. console.firebase.google.com → your project → gear icon →
   Project settings → Your apps. Register a web app if there isn't one
   (the `</>` icon; skip hosting). Copy the `firebaseConfig` values.
2. Edit `index.html` and paste those values into the block marked
   `FIREBASE CONFIG — PASTE YOURS HERE` at the top of the script.
   These web keys are identifiers, not secrets — safe in a public repo.
   The `databaseURL` must match exactly what Firebase shows
   (European databases end in `europe-west1.firebasedatabase.app`).
3. Firebase console → Build → Realtime Database → Rules tab → replace with:

   ```json
   {"rules": {"sessions": {"$code": {".read": true, ".write": true}}}}
   ```

   → Publish. This opens only the `sessions` branch and keeps the rest
   of the database closed.

## Using it

1. Both people open the live URL on their phones.
2. One taps **Create a session** and sends the 4-letter code to the other
   (WhatsApp works nicely). The other taps **Join session**.
3. Tap **Enable compass & location** and allow both prompts.
4. Hold the phone flat, screen up, like a paper map. The fixed pointer at
   the top of the dial is your phone's top edge. Turn until the coloured
   target wedge sits under it.
5. The divider bars go red → amber (within 30°) → green (within 10°).
   Both green = **ALIGNED** — the bars fuse and Android phones buzz.
6. Tap the **Mode** cell to switch between Face to face and About face
   (flipping it on either phone flips both).
7. **✕ Leave** (top right) returns to the start screen.

## Solo test

Pick a destination from the dropdown and tap **Solo test**. A cooperative
fake partner (Aussie Paul in Sydney, Kiwi Kev in Auckland, Paris Pierre,
and friends) always turns to their correct heading within a few seconds,
so the only green you have to earn is your own. Paris Pierre is the
sanity-check option from the UK — you already know roughly which way
France is.

## Troubleshooting

- **Compass jumpy or wrong** — wave the phone in a figure-of-eight to
  recalibrate the magnetometer. Keep it away from magnets and metal.
- **iPhone: compass prompt never appears again after tapping Don't Allow**
  — Settings → Safari → Motion & Orientation Access, or clear the site's
  website data.
- **No vibration on iPhone** — expected; Safari has no vibration API.
  The visual ALIGNED state still fires.
- **Session won't connect** — almost always a wrong or missing
  `databaseURL` in the config block, or rules not published.
- **Screen keeps dimming** — the app requests a wake lock, but some
  browsers decline it; adjust auto-lock in phone settings for long sessions.

## Ideas parked for later

- Web app manifest for a proper Add to Home Screen icon.
- Optional map showing both locations and the midpoint.
- Companion app: **Burrow** — point the phone into the ground at any angle
  and see where the straight chord through the Earth comes out.

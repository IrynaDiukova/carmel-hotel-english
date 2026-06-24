# Carmel Hotel — employee work standards (English)

Interactive reference for new Carmel Hotel staff. The user flips through cards:
rules, room codes, WhatsApp-style task examples, room inspection and preparation,
end of shift. Navigation is **Back** / **Next** only.

This is the **English** version. The Russian version lives in a separate project
(`carmel-hotel`).

Works as:
- **PWA** — mobile web app (desktop, tablet, phone; offline);
- **Telegram Web App** — native Back / Main buttons (SDK loads only inside Telegram).

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app: markup, styles, logic, all screen content |
| `carmel-logo.svg` | Carmel Hotel logo emblem (vector) |
| `icon.svg` | App icon (PWA) |
| `manifest.webmanifest` | PWA manifest |
| `sw.js` | Service Worker — offline cache |

No build step — plain static HTML/CSS/JS.

## Design

- Light-blue background, white cards, black text, Carmel teal accent.
- Task examples are **WhatsApp**-style windows: incoming "Task example" (white
  bubble) with a 👍 reaction, my reply (green bubble), italic explanation.
- **SMS** examples to the manager, room codes in a column, colored frames
  (important / forbidden / info), checklists.
- Progress bar, "X / N" counter, saved position (`localStorage`), swipes and arrows.

## Run locally

```powershell
python -m http.server 8080
```
Open <http://localhost:8080>.

## Publish on GitHub Pages

1. Repo: `https://github.com/IrynaDiukova/carmel-hotel-english` (Public).
2. Push:
   ```powershell
   cd "E:\Новая папка\Git\bin\carmel-hotel-english"
   git push -u origin main
   ```
3. **Settings → Pages** → branch `main` / `/(root)` → Save.
4. Link: `https://irynadiukova.github.io/carmel-hotel-english/`

## Editing content

All content is the `SCREENS` array in `index.html`. One screen:
```js
{ sec:"Tasks", icon:"🧽", title:"Clean a room", blocks:[ ...blocks... ] }
```

Blocks: `{p}` paragraph (`*bold*`), `{h}` subheading, `{list, ordered}`,
`{wa:[{in,react},{out}], head}` WhatsApp window, `{sms, right}` SMS example,
`{expl}` italic note, `{pins:[["1620","4114"],…]}`, `{box:"info|warn|danger", title,
blocks}` colored frame, `{check:[…]}` checklist. First screen is `{center:true}`
with `{logo}`, `{hero}`, `{sub}`.

# When — Marketing & Monetization Strategy Deck

Static, single-file, responsive slide deck for **When: Plans with Friends** (All Purpose Apps).

No build step. No dependencies. One `index.html`.

## Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "Strategy deck"
git branch -M main
git remote add origin git@github.com:<you>/when-deck.git
git push -u origin main
```

Then: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save.**

Live at `https://<you>.github.io/when-deck/` in about a minute.

Private repo? Pages needs GitHub Pro on private repos. Free alternatives: drag the folder onto Netlify Drop, or `vercel deploy`.

## Local preview

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## Controls

| Input | Action |
|---|---|
| Swipe / scroll | Next or previous slide |
| `←` `→` `↑` `↓` `space` | Move between slides |
| `Home` / `End` | First / last slide |
| `O` | Open the slide index |
| `F` | Fullscreen |
| Tap the progress bar | Jump to a slide |

Slide numbers persist in the URL hash — `#14` deep-links straight to a slide, so you can share a single point from the deck.

## Notes

- 22 slides, mobile-first. Type, spacing, and charts scale fluidly; the competitor table becomes cards under 720px.
- Fonts load from Google Fonts. For offline or fully self-contained use, download Bricolage Grotesque, Instrument Sans, and JetBrains Mono into `/fonts` and swap the `<link>` for `@font-face` rules.
- `prefers-reduced-motion` is respected — all animation drops out.
- To edit content, open `index.html` and find the numbered `<!-- 1 -->` … `<!-- 22 -->` comments. Slide titles in the index come from each section's `data-t` attribute.

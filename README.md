# ExOAte website redesign

This is a self-contained redesign package for the root of the existing GitHub Pages site.

## Files
- `index.html` — responsive layout, navigation, blog index, theme toggle and animated artwork.
- `assets/artwork.svg` — CMY hard geometry, splatter and halftone artwork shared by the right rail and logo fill.

## Install
1. Download and unzip this package.
2. Back up the current repository-root `index.html`.
3. Replace the root `index.html`, add the `assets/` folder, and replace `posts/2026-10-01-hcv.html` (its redirect was broken).
4. Keep `posts.json`, `posts/`, project folders and existing image folders.
5. Commit and push to `X08/exoatecom`.

The Blog page reads the existing `posts.json` file and lists HTML entries newest-first. Existing dated post URLs are kept as ordinary links, so the existing article files and route structure remain untouched.

## Logo font
`index.html` already declares `@font-face` for `assets/KabisatDemo.woff2` / `.ttf`. The font is not bundled; check that its licence allows web use before adding it. Until then the logo uses a heavy sans-serif.

## Notes
- Desktop uses menu / content / artwork columns. The artwork column and menu begin at equal widths.
- Collapsing the menu gives the content more room while preserving its inner left padding; footer text stays right-aligned.
- On narrow screens the artwork rail is hidden and the menu becomes a compact icon/number rail.
- The artwork animates continuously and respects `prefers-reduced-motion`.
- No third-party JavaScript is required. DM Sans and DM Mono are served from `assets/fonts/` (SIL Open Font License), so no requests go to Google.

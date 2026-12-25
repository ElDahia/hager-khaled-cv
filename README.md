# CV — Hager Khaled

Personal CV as a static website, in English and Arabic. No build step, no dependencies.

## Files

- `index.html` — English page
- `ar/index.html` — Arabic page (RTL)
- `assets/` — styles, scripts, fonts, and the downloadable `Hager_Khaled_CV.pdf`

## Open it

Double-click `index.html` (or `ar/index.html`) in any browser. To serve it locally:

```powershell
npx serve .
```

## Editing

All copy lives directly in the two HTML files. Keep the section ids (`#about`,
`#experience`, `#training`, `#education`, `#skills`, `#certificates`,
`#contact`) so the menu works.

## Print / save as PDF

The pages ship with print styles: `Ctrl+P` → Save as PDF gives a clean
one-column A4 CV (menu and buttons are hidden).

## Fonts

- Anybody and Public Sans — embedded in `assets/font.css` (SIL OFL, `assets/OFL.txt`)
- IBM Plex Sans Arabic — `assets/font-ar.css` + `assets/fonts/` (SIL OFL, `assets/OFL-IBM-Plex-Sans-Arabic.txt`)

## Layout direction

Opening built from the `design-taste-frontend` skill (manifest direction,
paper / ink / one clay accent `#ed4d22`).

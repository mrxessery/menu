# Menu Builder

A desktop-first restaurant menu editor built with React, Vite, TypeScript, and CSS.

## Run locally

```sh
npm install
npm run dev
```

Open the local URL printed by Vite. Use `npm run build` to create a production build.

## Use

- Edit the restaurant name, menu headline, logo, colors, and contact details in the left panel.
- Add menu pages at any time, switch between them, and delete pages you no longer need; each page has its own categories and products. Deleting a page asks for confirmation, and the final remaining page cannot be deleted.
- Add, edit, and delete categories and products. Categories can be arranged in any of the three menu columns.
- Upload product photos and review the automatically updated menu preview.
- Select **Export PDF** to download a landscape PDF containing all menu pages.
- Select **Print** to open the system print dialog, choose a printer or save as PDF, and review print settings before printing.
- Browser printing uses a full-page A4 landscape layout and omits categories without products. Edge-to-edge printing depends on the printer supporting borderless paper.

Menu content and uploaded images are stored locally in the browser's IndexedDB database on this device.

## Deploy to GitHub Pages

The workflow in `.github/workflows/pages.yml` builds the Vite app and deploys the `dist` folder when changes are pushed to `main` or `master`. In the repository settings, open **Pages** and set the build and deployment source to **GitHub Actions**. The workflow configures the `/menu/` base path for `https://mrxessery.github.io/menu/`.

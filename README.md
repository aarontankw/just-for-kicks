# Canvas & Couple

A one-page portfolio site for a freelance wedding and portrait photographer. Plain HTML and CSS, no build step.

## Structure

- `index.html` is the whole site (hero, portfolio grid, about, contact).
- `images/` holds the portfolio photos.
- `vercel.json` sets static-site deploy options.

## Deploy on Vercel

1. Import this repo at https://vercel.com/new.
2. Leave Framework Preset as **Other**, with no build command and no output directory changes.
3. Deploy.

To preview locally, open `index.html` in a browser, or run `npx serve .`.

## Adding photos

Five portfolio slots are still placeholders. In `index.html`, replace each placeholder `<div>` in the grid with:

```html
<img src="images/your-photo.jpg" alt="Describe the photo" style="display:block;width:100%;aspect-ratio:4 / 5;object-fit:cover">
```

Every photo needs alt text that describes it.

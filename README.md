# Curator

Handmade craft goods: greeting cards, tote bags, cups, stickers, and more.

![Curator site preview](docs/preview.png)

This is a static website (plain HTML, CSS and JavaScript, no build step) styled in sky blue and lavender.

## Project layout

- `index.html`: the main page (hero, product examples, how it works, order form)
- `styles.css`: styles and color palette
- `script.js`: product filter and mobile menu
- `thanks.html`: page shown after the order form is sent
- `404.html`: page shown for missing links
- `netlify.toml`: Netlify settings (publishes the repository root)

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy to Netlify

1. In Netlify, choose **Add new site → Import an existing project** and pick this repository.
2. Set the branch to deploy to `main`, leave the build command empty, and leave the publish directory empty (or `.`).
3. Deploy.

The order form uses Netlify Forms (`data-netlify="true"`), so submissions appear under **Forms** in the Netlify dashboard with no extra setup.

## Editing products

Each product is an `<article class="product">` in `index.html`. Change the name, description and price there. The `data-category` attribute controls which filter button shows it (`paper`, `bags`, `drinkware`, `home`, `accessories`).

# Curator

Handmade craft goods: greeting cards, tote bags, cups, stickers, and more.

![Curator site preview](docs/preview.png)

This is a static website (plain HTML, CSS and JavaScript, no build step) styled in sky blue and lavender.

## Project layout

- `public/index.html`: the main page (hero, product examples, how it works, order form)
- `public/styles.css`: styles and color palette
- `public/script.js`: product filter and mobile menu
- `public/thanks.html`: page shown after the order form is sent
- `netlify.toml`: Netlify settings (publishes the `public` folder)

## Run it locally

Open `public/index.html` in a browser, or serve the folder:

```bash
npx serve public
```

## Deploy to Netlify

1. In Netlify, choose **Add new site → Import an existing project** and pick this repository.
2. Leave the build command empty. The publish directory (`public`) is read from `netlify.toml`.
3. Deploy.

The order form uses Netlify Forms (`data-netlify="true"`), so submissions appear under **Forms** in the Netlify dashboard with no extra setup.

## Editing products

Each product is an `<article class="product">` in `public/index.html`. Change the name, description and price there. The `data-category` attribute controls which filter button shows it (`paper`, `bags`, `drinkware`, `home`, `accessories`).

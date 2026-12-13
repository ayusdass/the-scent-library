# The Scent Library by Ayus

A personal collection of 25 perfume bottles and samples. Browse by scent family, notes, occasion, season, or time of day. Each profile includes wear guidance, sources, and purchase links. Search, sorting, saved fragrances, and the hero mist run in the browser. All images and fonts are bundled, and the site has no build step.

## Publish on GitHub Pages

1. Unzip the download. Put its contents at the root of a public GitHub repository named `the-scent-library` under `ayusdass`. Include the hidden `.nojekyll` file and keep the folder structure.
2. In **Settings → Pages**, select **Deploy from a branch**. Select **main** and **/(root)**, then save.
3. Open the site once GitHub finishes publishing. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

The social preview is configured for `https://ayusdass.github.io/the-scent-library/`. If you use a different address, update the canonical, Open Graph and Twitter URLs in `index.html`. The Saved feature stores favorites in the current browser for the current site address.

## Add a perfume

1. Put its photo in `images/`. Use a lowercase, hyphenated name such as `my-new-perfume.webp`.
2. In `js/script.js`, copy a record in `FRAGRANCES`. Give it an unused numeric ID, set `image` to the photo path, fill in the notes, filters, wear guidance and links, and set its `group` using an existing record as a guide. Keep existing IDs so saved hearts still identify the same perfumes. If needed, add a photo credit under the same ID in `PRODUCT_PHOTOS`.
3. The page builds the card, the hero total and the results count from `FRAGRANCES`. Only the page descriptions in `index.html` (`description`, `og:description` and `twitter:description`) need the new total typed in by hand, because link previews read them without running the script.
4. Open the page and check that the new card appears in its scent family, in search, and opens its profile.

For a local preview, open `index.html` or run `python3 -m http.server 8000` in this folder and visit `http://localhost:8000/`.

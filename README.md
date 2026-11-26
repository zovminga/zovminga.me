# zovminga.me

This is the personal site of Azat Mingazov, Senior Data Analyst / Product Analyst: https://zovminga.me.

The site shows Azat's career as a graph. Click a node to open its panel. The texts are in English, Russian and Japanese.

## Files

- `index.html`: the full site with its styles, data and script. The site has no build step and uses no libraries.
- `404.html`: the page for addresses that do not exist.
- `cv/Azat_Mingazov_Data_Analyst.pdf`: the CV.
- `preview.png`: the link preview image, 1200 × 630.
- `CNAME`: the custom domain for GitHub Pages.

## Change a text

Each node is one record in `const TREE = [` in `index.html`. The `en` block of a node holds all its texts. The `ru` and `ja` blocks hold only the texts that differ from English. If a text is missing, the site shows the English text. The interface texts are in `const I18N`.

## Run the site on your computer

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish

GitHub Pages builds the site from the `main` branch after each push.

## Link to a language or a node

- `?lang=ru` or `?lang=ja` opens the site in that language.
- `#abtests` opens the node with the id `abtests`.

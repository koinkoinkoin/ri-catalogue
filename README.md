# IP Paris research infrastructure catalogue (Grist widget)

Custom widget for the Grist document of the IP Paris research infrastructure database
(grist.numerique.gouv.fr). It shows the infrastructures and their instruments with a search box,
five filters, a map of the sites, a detailed record and an overview for the management.

**This repository contains code only, never data.** The widget reads the records live from Grist,
with the access of the person viewing the Grist page.

## Use in Grist

1. Add a page with a **Custom** widget on the table `Infrastructures`.
2. Custom URL: the GitHub Pages address of this repository (`https://<account>.github.io/<repository>/`).
3. Access level: **Read selected table**.
4. In the widget's right panel, map **Catalogue data** to the computed column `catalogue_json`.

The column `catalogue_json` is defined in the data model (`python/datamodel_spec.py`): it is the only
list of the fields that the catalogue can display.

## Files

| File | Role |
|---|---|
| `index.html` | the widget (single page) |
| `leaflet.js` | map library, Leaflet 1.9.4 |
| `*.woff2` | Archivo and Crimson Pro fonts (IP Paris 2025 brand guidelines), served from here rather than Google |

Map background: Plan IGN from the IGN Géoplateforme (data.geopf.fr), free and without key.

## Licences

- Leaflet 1.9.4: BSD 2-Clause, © 2010-2023 Volodymyr Agafonkin, © 2010-2011 CloudMade.
- Archivo: SIL Open Font License 1.1, © The Archivo Project Authors (Omnibus-Type).
- Crimson Pro: SIL Open Font License 1.1, © The Crimson Pro Project Authors.
- Country outlines used when the map background cannot load: Natural Earth (public domain), via world-atlas.

# IP Paris research infrastructure database – record editor (Grist widget)

Custom widget for the Grist document of the IP Paris research infrastructure database
(grist.numerique.gouv.fr). Infrastructure managers see the infrastructures they are responsible for
and edit them, with their equipment, in a guided form: sections, help under each field (the column
definitions of the document), drop-down lists, format checks, a to-do list, and requests to the
database team for what they cannot create themselves (equipment, contact, network, label, site,
laboratory, infrastructure).

**This repository contains code only, never data.** The widget reads and writes the records live,
with the rights of the person signed in to Grist: the access rules of the document decide what each
person sees and may change, the widget cannot go beyond them.

## Use in Grist

1. Add a page "My records" with a **Custom** widget (any table, e.g. `Infrastructures`).
2. Custom URL: the GitHub Pages address of this repository (`https://<account>.github.io/<repository>/`).
3. Access level: **Full document access** (the widget reads several tables and the column definitions,
   and writes the changes and requests).

## Validation status

Each infrastructure and equipment record has a switch **Validated, ready for publication** under the
visibility card. It reads and writes the columns `content_validated` (Toggle) and `content_validated_on`
(Date, trigger formula `TODAY() if $content_validated else None`) of `Infrastructures` and `Equipment`.
Visibility says whether we *want* the record on the public website; validation says its content is *ready*.
Saving a content change on a validated record asks whether to keep it validated. Without these columns
in the document, the widget shows nothing new.

## Files

| File | Role |
|---|---|
| `index.html` | the widget (single page) |
| `*.woff2` | Archivo and Crimson Pro fonts (IP Paris 2025 brand guidelines), served from here rather than Google |

## Licences

- Archivo: SIL Open Font License 1.1, © The Archivo Project Authors (Omnibus-Type).
- Crimson Pro: SIL Open Font License 1.1, © The Crimson Pro Project Authors.

# CareTrack Practicum Theme

A HubSpot CMS theme built for the **CMS for Developers II: Best Practices** practicum.

## What's included

- **theme.json** — theme metadata.
- **fields.json** — global theme settings: colors, fonts, buttons, forms, header, and footer (inherits primary/secondary colors and logo from brand settings).
- **templates/**
  - `layouts/base.html` — base layout extended by all page templates.
  - `partials/header.html`, `partials/footer.html` — global partials with a drag-and-drop area.
  - `home.html` — homepage template combining all sections.
  - `content-page.html` — generic content page template.
- **sections/**
  - `hero-banner.html` — top-of-page hero with heading, subheading, and CTA.
  - `features-grid.html` — three-column feature highlight section.
  - `call-to-action.html` — centered CTA banner.
- **modules/**
  - `hero-banner.module/` — custom CTA button module with style fields (background/text color).
  - `feature-card.module/` — custom card module with content fields (icon, title, description) and style fields (background, title color, border).
- **css/**
  - `main.css` — combines `_reset.css`, `_layout.css`, and `_components.css` via `{% include %}`.
  - `theme-overrides.css` — applies theme field values (colors/fonts/buttons/forms/header/footer) globally using HubL.
- **js/main.js** — loaded with `require_js` and `defer: true`.

## Local development

This theme follows the [HubSpot CMS Boilerplate](https://github.com/HubSpot/cms-theme-boilerplate) structure and is built for use with the [HubSpot CLI](https://developers.hubspot.com/docs/cms/developer-reference/local-development-cli):

```bash
npm install -g @hubspot/cli
hs init
hs upload . caretrack-practicum-theme
hs watch . caretrack-practicum-theme
```

## Notes

- Brand colors and logo are inherited from the account's **Brand Settings** (`brand_settings.*`), with sensible defaults if none are configured.
- All style values used across templates and modules are read from `theme.*` (set in `fields.json`), keeping the design consistent and editable from the Theme Settings panel.

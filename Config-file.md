# Config file

The `_config.yml` file, found in the root of the project contains many important settings for the Jekyll site. Most of these will not need to change on a normal basis, but the following are notable:

Attribute | Type | What it does
--- | --- | ---
`title` | String | Global title which follows the page title on all pages across the site
`description` | String | Description used for landing page, as well as a fallback for when a description is not provided for a page
`primary_navigation` | Array | Defines the link that appear in the global/mobile navigation menu (see below for additional detail)
`beta` | Boolean | _(optional)_ Set to `true` to show the beta banner across the top of all pages on the site

## Primary navigation
```
primary_navigation:
  - name:
      en: Home
      es: Página principal
    url:
      en: "/"
      es: "/"
  - name:
      en: Topics
      es: Temas
    url:
      en: "/topics/"
      es: "/topics/"
  - name:
      en: Laws & Regulations
      es: Leyes y reglamentos
    url:
      en: "/law-and-regs/"
      es: "/law-and-regs/"
  - name:
      en: File a Complaint
      es: Presente una queja
    url:
      en: "/file-a-complaint/"
      es: "/es/presente-una-queja/"
  - name:
      en: Cases
      es: Casos
    url:
      en: "/cases/"
      es: "/cases/"
  - name:
      en: Give Us Feedback
      es: Denos su opinión
    url:
      en: "/feedback/"
      es: "/feedback/"
```
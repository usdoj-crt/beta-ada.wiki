# Config file

The `_config.yml` file, found in the root of the project contains many important settings for the Jekyll site. Most of these will not need to change on a normal basis, but the following are notable:

Attribute | Type | What it does
--- | --- | ---
`title` | String | Global title which follows the page title on all pages across the site
`description` | String | Description used for landing page, as well as a fallback for when a description is not provided for a page
`primary_navigation` | Array | Defines the link that appear in the global/mobile navigation menu (see below for additional detail). There are both short and long titles with the short titles appearing on smaller screen widths than the long titles. 
`beta` | Boolean | _(optional)_ Set to `true` to show the beta banner across the top of all pages on the site

## Primary navigation
```
primary_navigation:
  primary_navigation:
  - name:
      en: Home
      en-short: Home
      es: Página principal
    url:
      en: "/"
      es: "/"
  - name:
      en: Featured Topics
      en-short: Featured Topics
      es: Featured Topics
    url:
      en: "/topics/"
      es: "/topics/"
  - name:
      en: Laws, Regulations & Standards
      en-short: Laws & Regulations
      es: Laws, Regulations & Standards
    url:
      en: "/law-and-regs/"
      es: "/law-and-regs/"
  - name:
      en: Guidance & Resource Materials
      en-short: Resources
      es: Guidance & Resource Materials
    url:
      en: "/resources/"
      es: "/resources/"
  - name:
      en: Enforcement
      en-short: Enforcement
      es: Enforcement
    url:
      en: "/cases/"
      es: "/cases/"
  - name:
      en: File a Complaint
      en-short: File a Complaint
      es: Presente una queja
    url:
      en: "/file-a-complaint/"
      es: "/es/presente-una-queja/"
```
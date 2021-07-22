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
  - name: Home # Title of link
    url: "/" # Path to page
  - name: ADA Topics
    url: "/topics/"
  - name: File a Complaint
    url: "/filing-a-complaint/"
  - name: Give Us Feedback
    url: https://touchpoints.app.cloud.gov/touchpoints/73c5715c/submit
    external: true # Required when link points to an external website
    classes: display-none desktop-lg:display-block # Optionally add CSS classes to the particular link
```
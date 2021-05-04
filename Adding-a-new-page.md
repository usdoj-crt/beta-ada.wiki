# Adding a new page

## Page template

Located at [`_layouts/page.html`](https://github.com/usdoj-crt/beta-ada/blob/main/_layouts/page.html), this is the template that is most frequently used on beta.ada.gov. It is responsible for creating content pages like [Intro to ADA](https://github.com/usdoj-crt/beta-ada/blob/main/_pages/guides/intro-to-ada.md).

### Page template front matter

The page template uses [Jekyll front matter](https://jekyllrb.com/docs/frontmatter/) heavily to account for variations within the site. Below are the the potential front matter attributes that you can use. Some are listed as _(optional)_. These can be used to alter the appearance of a page.

Attribute | Type | What it does
--- | --- | ---
`title` | String | Title for the page visible in the `<H1 />` at the top of the page as well as the browser tab and metadata
`permalink` | String | Path that the page renders relative to the site's `baseurl`
`layout` | String | _(optional)_ Set to `page` by default
`sidenav` | Boolean | _(optional)_ Set to `true` by default, setting to `false` will hide the side navigation
`lead` | String | _(optional)_ Large text that renders below the `<H1 />`
`short_title` | String| _(optional)_ Set if you want the side navigation title to differ from the page `title`.

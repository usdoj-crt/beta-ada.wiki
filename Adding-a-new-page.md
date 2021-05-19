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
`short_title` | String| _(optional)_ Set if you want the side navigation title to differ from the page `title`
`published` | Boolean| _(optional)_ Set to false to prevent the page from being published as part of the build

## General workflow
### 1. Start development server
In order to preview your changes on your local machine it is necessary to have the Jekyll development server running. Follow the instructions in the README to learn how to [run the application](https://github.com/usdoj-crt/beta-ada#running-the-application).

### 2. Create a new branch
#### Atom
1. Switch to the `main` branch
1. Click the "Fetch" button
1. Click the `main` branch button again
1. Give the branch a unique name and click the "New branch" button

#### Terminal
Within your project folder:
1. Run `git checkout main`
1. Run `git pull`
1. Run `git checkout -b new-unique-page`

### 3. Create new file(s)
1. Within Atom, create a new file in the `_pages` directory. Be sure to create the file within a folder that will allow it to be easily found in the future. For example all of the guide pages (such as Intro to ADA) are found within `_/pages/guides/`. Be sure to give the file a unique name as well, using the format `my-new-page.md` (no spaces or special characters).
1. Copy and paste the required front matter in as your starting point, replacing with your own unique content:
```
---
title: Introduction to the Americans with Disabilities Act
permalink: /guides/intro-to-ada/
---

Hello world!

```

### 4. Add page content
1. Using [markdown](https://www.markdownguide.org/basic-syntax/), add your content to the markdown file.
1. For more advanced content, such as content nested within an accordion, reference the documented [markdown widgets](https://github.com/usdoj-crt/beta-ada/wiki/Markdown-widgets).
1. In the event that a component is need that does not already have a custom markdown widget, reference the [USWDS documentation](https://designsystem.digital.gov/components/overview/) to copy the HTML markup of the desired component.

### 5. Push your changes
#### Atom
1. Click the "Stage All" button in the "Unstaged Changes" bar
1. Once you've staged your changes, enter a commit message. Finalize by clicking the Commit button.
1. When you're ready to share your changes to GitHub, click the Push button in the Status Bar
1. Visit the [beta-ada](https://github.com/usdoj-crt/beta-ada) repo to create a new Pull request.

#### Terminal
Within your project folder:
1. Run `git add .`
1. Run `git commit -m "First draft of new page"`
1. Run `git push origin new-unique-page`
1. Visit the [beta-ada](https://github.com/usdoj-crt/beta-ada) repo to create a new Pull request.
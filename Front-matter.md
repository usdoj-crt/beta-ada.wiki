## Page template

The page template uses [Jekyll front matter](https://jekyllrb.com/docs/frontmatter/) heavily to account for variations within the site. Below are the potential front matter attributes that you can use. Some are listed as _(optional)_. These can be used to alter the appearance of a page.

Attribute | Type | What it does
--- | --- | ---
`title` | String | Title for the page visible in the `<H1 />` at the top of the page as well as the browser tab and metadata
`permalink` | String | Path that the page renders relative to the site's `baseurl`
`layout` | String | _(optional)_ Set to `page` by default
`sidenav` | Boolean | _(optional)_ Set to `true` by default, setting to `false` will hide the side navigation
`compact` | Boolean | _(optional)_ Set to `false` by default. When set to `true`, page width will be restricted for readability.
`lead` | String | _(optional)_ Large text that renders below the `<H1 />`
`short_title` | String| _(optional)_ Set if you want the side navigation title to differ from the page `title`
`disclaimer` | Boolean| _(optional)_ Set to `true` to show disclaimer about content being in beta. Format: YYYY-MM-DD HH:MM:SS
`print` | Boolean | _(optional)_ Set to `true` to show the print page button
`lang` | String | _(optional unless there is a translation)_ Set to the two letter abbreviation for the language the page is in
`news-item` | Boolean | _(optional)_ Set to true if you want the page to display on the Homepage news section
`publish-date` | Date | _(optional unless news-item is true)_ Adds a date and time stamp which sorts the news items on the Homepage
`updated-date` | Date | _(optional)_ Adds an updated date to the page if the page content has been revised
`sidenav-pdf` | Object | _(optional)_ Has two subfields: title and filename. Each of which take a string. If these values are set, a download pdf button will appear on the page with the title provided here and will link to the provided filename
`tags` | Array | _(optional)_ A list of string values that associate the page with other pages
`related-content` | Boolean | Set to true if you want the related content box to appear on the page. The related content box will reference the listed tags.
`ref` | String | _(optional unless there is a translation)_ Set this to a common string that will be referenced by pages that are translations of this page. 
`back-to-top` | Boolean | _(optional)_ Set to true if you want to enable a back to top button on mobile and tablet screens. Only necessary for very long pages.
`subnavigation` | Boolean | _(optional)_ Set to true if you want to enable nested navigation in the page side navigation. Use on long pages only.
`redirect_from` | String | _(optional)_ Lets say you move a page to a new location within the pages directory, you can list the old location in this front matter field on the new page so that the Jekyll Redirects plugin will direct people to the new page if they use the old URL.
`redirect_to` | String | _(optional)_ Use this for directing users to external URLs from internal urls. This is a client side redirect. 

If the page has a card associated with it (such as topics), the following should be added to the front matter, substituting with the appropriate values:

```
card:
  title: Introduction to the ADA
  description: |-
    Find out how the ADA is structured, and how it protects the rights of people with disabilities.
  image: landing/intro_ada.jpg
  alt: A teacher and a student sitting at a table signing to one another
  position: top # Alignment of photo within card (optional)
  href: /topics/intro-to-ada/
```

## Index page Hero
 
Currently, the index page has hero image associated with it. This is configured in the front matter of the index page. This hero image optionally contains a heading, content, and a news-widget. Hero should have the following parameters:

* **alt**: This is a subobject for the hero's alt attribute that must have the following parameters:
    * **desktop**: This is the alt text that will be used when the client is on desktop for the image
    * **mobile**: This is the alt text that will be used when the client is on mobile for the image

* **heading**: This is the heading text that will appear along with the hero image

Hero may optionally have any combination of the following parameters:

* **content**: This is typically a paragraph of text that displays underneath the heading.
* **news-widget**: news-widget is an information box that will appear underneath the heading and underneath of 'content' if it is populated. It is used to highlight and link to a particular news item. It should have the following parameters:
    * **title**: This is heading text that appears inside of the news item widget and is used to describe the item we should be linking to
    * **link**: This is a subobject for the news-widget's link. It is displayed as a button. It should have the following parameters:
        * **text**: the link's text that will appear inside of the button
        * **href**: the actual link to the content we want to link to
 

An example of how hero may be configured is as follows:

```
hero:
  alt:
    desktop: |-
      Three people, two with visible disabilities, relaxing and talking outside.
    mobile: |-
      Five people, some with visible disabilities, hanging out on a rooftop deck while talking and laughing.
  heading: |-
    The Americans with Disabilities Act (ADA) protects people with disabilities from discrimination.
  content: |-
    Disability rights are civil rights. From voting to parking, the ADA is a law that protects people with disabilities in many areas of public life.
  news-widget:
    title: |-
      Find out more about our work in the Civil Rights Division
    link:
      text: Learn More
      href: https://www.justice.gov/crt/our-work
```
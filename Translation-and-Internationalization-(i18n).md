Presenting the ADA site in multiple languages requires a bit of finagling and re-configuration. The relevant information will be described on this page. It's important to note that there are five things to consider when adding translated content:
1. Primary Navigation
2. The content itself
3. Other content that is re-used across pages
4. Meta content
5. Translation Toggle

We'll start with the Primary Navigation. 

## Primary Navigation

The primary navigation is defined in the `_config.yml` file. A YAML collection starting with the key of 'primary_navigation' defines the values used for the navigation links. Each link in the primary nav is first denoted by a field of 'name'. There are then two values for name, each depending on the translation (more can be added). The translation itself is denoted by the two-letter abbreviation for the language. At the moment, we have English (en) and Spanish (es). Additional languages will need to have their values specified here with new key-value pairs. 
Next there is a 'url' value which specifies the location of the page to be used by the link. Note that again we use the two letter abbreviation for the language to choose which URL to use depending on the page language. Since most pages are untranslated at the moment, the URLs are identical for both English and (future) Spanish translations.

That's it for the primary navigation.

## Translated Content

The main English language content exists in the `_pages` folder. There is one subfolder `/es` for Spanish translation documents. Other languages should have their own subfolder. For example: `/de` for German or `/fr` for French. The translated files then exist within that folder. Ideally, the organization of the `/es` folder would be identical to the organization of the top-level `_pages` folder. 
Within the Frontmatter of the document is the permalink that points to the page's location in the language's subfolder. Critically there are two other variables: a `lang` variable and a `ref` variable. The `lang` variable must correspond to the two letter abbreviation for the language the page is in. If there is no lang variable present, the assumption is that the language is English. The `lang'. variable is how our components in the `_includes` folder know what content to reference in the `_data` folder, and how to make any other necessary changes for translated content. The `ref` variable links pages across translations so that they can reference each other.

## Translating Re-usable content

Re-usable content is any content used across multiple pages. Currently, the majority of this content exists in the `_data` folder. If you go into that folder you'll note that there are subfolders named with the two letter abbreviation for the language the content is in (currently 'en' and 'es'). Any new language should have a new folder created for it. It will need a `i18n.yml` file with the same keys as the English or Spanish `i18n.yml` files. You can just copy over the content from one of the existing `i18n.yml` files and then replace the values with your new translated content.  

### How is the reusable content put into our pages by Jekyll?

Jekyll first looks for a `page.lang` variable, which is the variable mentioned before that needs to go into the Frontmatter of any translated page. If the `page.lang` variable does not exist, then we tell Jekyll to use `en` for English. Here's the code:
`{% assign lang = page.lang %}
{% if lang==nil %}{% assign lang="en" %}{% endif %}`

We can now use `lang` to reference the page language. Any re-usable content that is in the `_data` directory can be referenced using the variable in the following way:
`{{site.data[lang]['i18n']}}`

The `[lang]` part allows us to dynamically set the language subfolder in the `_data` folder based on the language of the page. This allows us to choose whether we want to use the re-usable content from the `/en` or `/es` internationalization (`i18n.yml`) files. From there, it's just a matter of referencing the key that you want to take the value from in the i18n YAML file. 

For example, if you want to set the banner at the top of the page to read 'This is a BETA site' or 'Este es un sitio BETA' depending on the page language, you would grab that value from the data internationalization files like so: `{{site.data[lang]["i18n"].beta}}`

### Meta tags specific to each language ###
For Google and other search engines to know that your site is in a particular language, and that there are translations available, you need to set a few meta tags in the Head section of your HTML. This additional content allows Google and other search engines to provide your site to users searching in languages other than English. 

To do this we need a few things:
1. A way to reference a page and it's translation, so we can link to the alternate page
2. A way to grab all the translations when there are more than one
3. A way to make sure we include the languages other than the language of the current page

We can accomplish this using templating and the `ref` variable in the page's frontmatter. 
To link a page with its translation, we include a variable in both pages called `ref`, short for reference. For the 'file-a-complaint' and it's translation 'presente-una-queja' the ref values in each page are set to 'complaint'. The ref values can be anything, but they just need to be the same on a page and its translation.

Then in the `meta.html` _includes file, we first assign a `lang` variable and grab every page of the site. `{% assign lang = page.lang %}
{% if lang==nil %}{% assign lang="en" %}{% endif %}
{% assign pages=site.pages | where:"ref", page.ref | sort: lang %}`
This allows us to do two things:
1. Grab all the translations
2. Filter those pages by the `ref` variable and by language.

That's what happens further down the page:
`  {% for item in pages %}
    {% if item.lang!=lang and item.ref!=nil and item.ref==ref %}
      <link rel="alternate" hreflang={{item.lang}} href={{item.url | relative}}>
    {% endif%}
  {% endfor %}`

Here we are stepping through each of our site's pages, and only adding a link to the pages if they have a language that isn't the current page's language, and also has a `ref` value equal to our site's `ref` value. 

This creates our alternate links for SEO!

### Language Toggling ###

On each page that has translated content we are providing users with a means to get to that translated content. Basically we're putting a link on the page to the translations.
Here's how we do that.

The toggle component exists in the `_includes` folder and is called `toggle-language.html`. Here's the code:
`{% assign lang = page.lang %} {% assign ref = page.ref %}`
`{% if lang==nil %}{% assign lang="en" %}{% endif %} {% assign pages=site.pages | where:"ref", ref | sort: lang %}`
`<div id="crt-page--langtogglebutton--wrapper" class="display-flex flex-column flex-align-end margin-bottom-2">`
`{% for item in pages %} {% if item.lang!=lang and item.ref!=nil and item.ref==ref %}`
    `<a href={{item.url | relative_url}} id="crt-page--langtogglebutton" class="text-bold">{% if item.lang=='es' %}{{ 'En espa&ntilde;ol ''}}{% elsif item.lang=='en' %}{{ 'English' }}{% endif %}</a>`
   `{% endif%}`
`{% endfor %}`
`</div>`

This should be very reminiscent of the Meta tag code. It's conceptually the same. The main difference comes in where the link text is displayed. We are using an if statement to change the link text based on the page language. When a new translation is added, a new `elsif` condition will need to be added to this section of the code. For example, if we added a French translation:
`{% elsif item.lang=='fr' %}{{' En Français '}}`
That's it!

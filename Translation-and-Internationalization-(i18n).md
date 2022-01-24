Presenting the ADA site in multiple languages requires a bit of finagling and re-configuration. The relevant changes and sections will be described on this page. It's important to note that there are essentially three things to consider when adding translated content:
1. Primary Navigation
2. The content itself
3. Other content that is re-used across pages

We'll start with the Primary Navigation, which is defined in the `_config.yml` file. 

## Primary Navigation

The primary navigation is defined in the `_config.yml` file. A YAML collection starting with the key of 'primary_navigation' defines the values used for the navigation links. Each link in the primary nav is first denoted by a field of 'name'. There are then two possible values for name, each depending on the translation. The translation itself is denoted by the two-letter abbreviation for the language. At the moment, we have English (en) and Spanish (es). Additional languages will need to have their values specified here with new key-value pairs. 
Next there is a 'url' value which specifies the location of the page to be used by the link. Note that again we use the two letter abbreviation for the language to choose which path to go to depending on translation. Since most pages are untranslated at the moment, the URLs are identical for both English and Spanish translations.

That's it for the primary navigation.

## Translated Content

The main English language content exists in the `_pages` folder. There is one subfolder `/es` for Spanish translation documents. Other languages should have their own subfolder. Within the Frontmatter of the document is the permalink that points to the page's location in the language's subfolder. Critically there is also a `lang` variable. The `lang` variable must correspond to the two letter abbreviation for the language the page is in. If there is no lang variable present, the assumption is that the language is English. The `lang'. variable is how our components in the `_includes` folder know what content to reference in the `_data` folder, and how to make any other necessary changes for translated content.

## Translating Re-usable content

Re-usable content is any content used across multiple pages. Currently, the majority of this content exists in the `_data` folder. If you go into that folder you'll note that there are subfolders named with the two letter abbreviation for the language the content is in. Any new language should have a new folder created for it. It will need a `i18n.yml` file with the same keys as the English or Spanish `i18n.yml` files. You can just copy over the content from one of the existing `i18n.yml` files and then replace the values with your new translated content.  

### How is the reusable content put into our pages by Jekyll?

Jekyll first looks for a `page.lang` variable, which is the variable mentioned before that needs to go into the Frontmatter of any translated page. If the `page.lang` variable does not exist, then we tell Jekyll to use `en` for English. Here's the code:
`{% assign lang = page.lang %}
{% if lang==nil %}{% assign lang="en" %}{% endif %}`

We can now use `lang` to reference the page language. Any re-usable content that is in the `_data` directory can be referenced using the variable in the following way:
`{{site.data[lang]['i18n']}}`

The `[lang]` part allows us to dynamically set the language subfolder in the `_data` folder based on the language of the page. This allows us to choose whether we want to use the re-usable content from the `/en` or `/es` internationalization (`i18n.yml`) files. From there, it's just a matter of referencing the key that you want to take the value from. 

For example, if you want to set a button to read 'English' or 'En espanol' depending on the page language, you would grab that value from the data internationalization files like so: `{{site.data[lang]["i18n"].language-toggle}}`
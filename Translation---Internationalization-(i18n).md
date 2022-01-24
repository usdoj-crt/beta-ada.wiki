Presenting the ADA site in multiple languages requires a bit of finagling and re-configuration. The relevant changes and sections will be described on this page. It's important to note that there are essentially three things to consider when adding translated content:
1. Primary Navigation
2. The content itself
3. Other content that is re-used across pages

We'll start with the Primary Navigation, which is defined in the _config.yml file. 

## Primary Navigation

The primary navigation is defined in a YAML collection starting with the key of 'primary_navigation'. Each link in the primary nav is first denoted by a field of 'name'. There are then two possible values for name, each depending on the translation. The translation itself is denoted by the two-letter abbreviation for the language. At the moment, we have English (en) and Spanish (es). Additional languages will need to have their values specified here with new key-value pairs. 
Next there is a 'url' value which specifies the location of the page to be used by the link. Note that again we use the two letter abbreviation for the language. 

That's it for the primary navigation.
 
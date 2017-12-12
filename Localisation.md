The BreakOut website can be displayed in multiple languages. The language that is displayed is determined by the users preferred language set by its browser. See https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Language for details on how the `Accept-Language` HTTP Header works. 

In order to switch your language for development, it is recommended to use a browser plugin, such as [Quick Language Switcher](https://chrome.google.com/webstore/detail/quick-language-switcher/pmjbhfmaphnpbehdanbjphdcniaelfie?hl=en) for Chrome.

# Localisation with language files
Parts of the website, especially short strings used in forms, etc. are localised using language files located in `resources/translations/translations.{language}.js`. 

The files are structured in the following format:

```json
{
    "NAME_OF_HANDLEBARS_FILE": {
        "NAME_OF_KEY": "This will be filled in as the value"
    }
}
```


## In Handlebars
In Handlebars those language files can be used with a handlebars helper like the following

In `name_of_handlebars_file.handlebars`

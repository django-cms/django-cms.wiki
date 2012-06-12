# How django CMS behaves
## How django CMS determines the user's preferred language

django CMS determines the user's language based on (in order):

* the last language the user chose in the language chooser
* the language that the browser says its user prefers

## How django CMS determines what language to serve

Once it has identified a user's language, it will try to accommodate it using the languages set in [**CMS_LANGUAGES**] (http://docs.django-cms.org/en/latest/getting_started/configuration.html#cms-languages).

If [**CMS_LANGUAGE_FALLBACK**] (http://docs.django-cms.org/en/latest/getting_started/configuration.html#cms-language-fallback) is True, and if the user's preferred language is not available for that content, it will use the fallbacks specified for the language in [**CMS_LANGUAGE_CONF**] (http://docs.django-cms.org/en/latest/getting_started/configuration.html#cms-language-conf).

## What happens

1. your browser wants Italian content
1. the CMS is set up to provide content in English and Italian
1. you visit / on the site (and Italian content is available)
    * the content is served in Italian
    * all link URLs (menus etc) will be prepended with /it
    * the page is served at / (i.e. no redirection has taken place)
1. now you visit one of those links /it/whatever
    * the page is served at /it/whatever


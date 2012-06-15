# How django CMS behaves
## How django CMS determines the user's preferred language

django CMS determines the user's language based on (in order):

* the last language the user chose in the language chooser
* the language that the browser says its user prefers

## How django CMS determines what language to serve

Once it has identified a user's language, it will try to accommodate it using the languages set in [**CMS_LANGUAGES**] (http://docs.django-cms.org/en/latest/getting_started/configuration.html#cms-languages).

If [**CMS_LANGUAGE_FALLBACK**] (http://docs.django-cms.org/en/latest/getting_started/configuration.html#cms-language-fallback) is True, and if the user's preferred language is not available for that content, it will use the fallbacks specified for the language in [**CMS_LANGUAGE_CONF**] (http://docs.django-cms.org/en/latest/getting_started/configuration.html#cms-language-conf).

## What django CMS shows in your menus

If [**CMS_HIDE_UNTRANSLATED**] (http://docs.django-cms.org/en/latest/getting_started/configuration.html#cms-hide-untranslated) is True (the default) then pages that aren't translated into the desired language will not appear in the menu.

## What happens

1. the situation:
    * your browser wants Italian content
    * the CMS is set up to provide content in English and Italian
    * CMS_HIDE_UNTRANSLATED is False
1. you visit / on the site (and Italian content is available)
    * the content is served in Italian
    * all link URLs (menus etc) will be prepended with /it
    * the page is served at / (i.e. no redirection has taken place)
1. now you select one of those links /it/whatever that is available in Italian 
    * the page is served at /it/whatever
    * Italian content is served
1. now you select a link to a page *not* available in Italian
    * the link is still /it/some/other/page
    * you get the English version because Italian's not available
    * the page path is /en/some/other/page (i.e. it has redirected)
    * all links on /en/some/other/page are prepended with /en - even if they are available in Italian **(bad)**
    * if you now visit / or any other page without a language prefix, you'll get content in English - even though your browser wants Italian **(bad)**

### Notes on the above
This goes wrong when you visit any page at /en. 

As soon as you do that, the system sets a **_django_language_** cookie (which will expire when the browser is quit) with content "en". From now on, the system thinks that you want English content.

Note that this could happen:

* because you chose English in the language selector (**good**)
* because you arrived at a /en page from a search engine (**bad**)
* because the page you wanted in Italian redirected you to an English one without warning or choice (**very bad**)

The equivalent of this would be that you glanced at the headlines in English of a newspaper on the tram over someone's shoulder (because there were no Italian newspapers around) and from then on everyone spoke to you in English, even though you had a badge on your jacket saying "preferred language: Italian".

### What should happen
* Your language cookie should only ever get set or changed if:
    * you chose a language in the language selector
    * your browser has asked for a language (but this can't override your choice above)
* if your cookie says "it":
    * the content should be served in Italian wherever available    
    * links on a page should be to /it content where available, and fallback where not
    * when visiting a page only available in English
         * content will have to be in English
         * links should be to Italian content where possible
When the user visits a page, django CMS chooses a language based on (in order of preference):

* the last language the user chose in the language chooser
* the language that the browser says its user prefers

Once it has identified a user's language, it will try to accommodate it using the languages set in [**CMS_LANGUAGES**] (http://docs.django-cms.org/en/latest/getting_started/configuration.html#cms-languages).

If [**CMS_LANGUAGE_FALLBACK**] (http://docs.django-cms.org/en/latest/getting_started/configuration.html#cms-language-fallback) is True, and if the user's preferred language is not available for that content, it will use the fallbacks specified for the language in [**CMS_LANGUAGE_CONF**] (http://docs.django-cms.org/en/latest/getting_started/configuration.html#cms-language-conf).


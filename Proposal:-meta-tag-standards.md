a standard way of publishing item metadata as meta tags in templates for django CMS and its ecosystem

# Why

* many applications have useful metadata to publish
* often users want better control over what gets published
* but there's no obvious preferred way to do it, which means many different and even incompatible ways get used

Rather than require every application that uses the same site base template to override the meta tags block so it can publish its pages' meta tags in its own way, it would be much more elegant if the base template contained a block that *could* be overridden if necessary, but doesn't need to be if the other applications' views are compatible with it.
 
# Existing package to build on

* https://github.com/nephila/django-meta
* https://github.com/nephila/django-meta-mixin
* https://github.com/nephila/djangocms-page-meta



# Notes on metatags

W3C rules for metatags:

* there are three 'kinds' of metatag: `name` (document metadata), `http-equiv` (pragma directives) and `charset`, exactly one of which must be declared as an attribute
* there can be multiple `name` metatags in a document, but only one `charset` metatag
* `name` and `http-equiv` metatags must have a content attribute, but charset metatags cannot

# Proposed solution

We are really concerned only with document (i.e. `name` metatags). We don't care about the other kinds: they are not the kind of thing that most django-CMS-integrated applications will be touching on the fly, still less django CMS content managers.

Here's a list of standard metadata names: http://www.w3.org/TR/html5/document-metadata.html#standard-metadata-names

All the metatags we care about are in this form:

    <meta name="xxxxxxx" content="yyyyyyy"> 

e.g.

  <meta name="description" content="A PhD thesis on metatags - you'll never understand it">
  <meta name="keywords" content="all, the, search, engines, ignore, these">

And we can use a very simple dictionary to store them:

    {
        "description": "Searchable archive of news items",
        "keywords": "sex, drugs, rock and roll",
        "author": "Ernest Hemingway",
    }

And a simple block to extract them    

    {% for name,content in meta.items %}
        <meta name="{{ name }}" content="{{ content }}" />
    {% endfor %}

# Applications that use the same scheme

## Templates

Extending templates can override this block or use `{{ block.super }}` or whatever they need to do, but other applications that want to make use of it can rely on a standard way of getting this metadata published.

This will make both project templates and application templates cleaner and easier to maintain.

## Views

Any application that wants to take an advantage of this block can simply place a dictionary of dictionaries called `meta` into the context, each dictionary containing name and value for each attribute of the meta tag.

# django CMS

django CMS would need to be adapted to share the same metadata template code. To allow older versions of django CMS to work with it, we could use something like:

    {% if meta %}
        # get the new-style metadata  
    {% else %}
        <meta name="description" content="{% page_attribute meta_description %}"/>
    {% endif %}

# `<title>` and page title

Of course `<title>` is not part of the meta tags, but people often need to manage it.
 
In django CMS we have:

* the 'standard' Page title
* the menu title (a short version, used by menus etc)
* a custom title, for `<title>` elements

It seems reasonable to expect that other applications that integrate with django CMS will also need to make use of these three different kinds of titles, so similarly we could make them available in a single base template that would work for all those applications:

    <title>{{ custom_title|default:title }}</title>
    ...
    <h1>{{ title }}</h1>
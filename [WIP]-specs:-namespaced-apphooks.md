Django CMS already supports namespaced apphooks. Meaning that it is possible to attach the same [apphook at multiple locations in the pagetree](http://django-cms.readthedocs.org/en/latest/extending_cms/app_integration.html#attaching-an-application-multiple-times), each with a different [url namespace](https://docs.djangoproject.com/en/1.7/topics/http/urls/#url-namespaces).

Implementing an Application that handles this in a clean and complete way is very hard though. This spec strives to define how such an App should be structured and what needs to be taken care of. Implementing this spec should produce documentation and a library that aids with this process.

## Example Usecase: blog/news app

Blog and News is very similar, but still has certain differences. So this is the ideal example of an application that can benefit a lot from multiple (configurable) namespaces.

This Newsblog app would come with an apphook that contains the main views (lists by date and author, detail view, navigation, ...) and some cms plugins (latests posts, post teaser, ...).

Each instance of the Newsblog (instance==Apphook with a unique namespace) would have some configuration:

 * show authors (bool): whether authors should be displayed in the frontend (and backend) *// useful for "news"-mode rather than "blog"*
 * category set (implies a re-usable app that provides categories sets) *// not all instances of the Newsblog use the same categories* 
 * Name
 * ...



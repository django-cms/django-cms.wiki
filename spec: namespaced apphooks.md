Django CMS already supports namespaced apphooks. Meaning that it is possible to attach the same [apphook at multiple locations in the pagetree](http://django-cms.readthedocs.org/en/latest/extending_cms/app_integration.html#attaching-an-application-multiple-times), each with a different [url namespace](https://docs.djangoproject.com/en/1.7/topics/http/urls/#url-namespaces).

Implementing an Application that handles this in a clean and complete way is very hard though. This spec strives to define how such an App should be structured and what needs to be taken care of. Implementing this spec should produce documentation and a library that aids with this process.

## Example Usecase: blog/news app

Blog and News are very similar, but still have some distinct differences. So this is the ideal example of an application that can benefit a lot from multiple (configurable) namespaces.

This Newsblog app would come with an apphook that contains the main views (lists by date and author, detail view, navigation, ...) and some cms plugins (latests posts, post teaser, ...).

Each instance of the Newsblog (instance==Apphook with a unique namespace) would have some configuration. e.g:

 * Name
 * show authors (bool): whether authors should be displayed in the frontend (and backend) *// useful for "news"-mode rather than "blog"*
 * enable tags (bool)
 * enable categories (bool)
 * list ordering (*newest first*|*oldest first*)
 * show *previous*|*next* links (bool)
 * category set (implies a re-usable app that provides categories sets) *// not all instances of the Newsblog use the same categories. Other Apps might share the same categories though* 
 * require lead-in (bool)
 * ...

The Application has to take special care that:

 * in all list views, selects and navigations only items that belong to the corresponding namespace are displayed (in admin and the frontend)
   * all templates must use correct ``{% url ... %}`` statements with the "application namespace" (not the instance namespace)
   * views must take care that the current instance namespace is set correctly (see [this stackoverflow answer](http://stackoverflow.com/questions/2030225/how-to-get-current-app-for-using-with-reverse-in-multi-deployable-reusable-djang/13249060#13249060) on the subject. IMHO this behaviour for views should be in Django itself. And maybe it has since been added.)
 * plugins like "latest posts" need to be able to select from which namespace the posts should be (and hide the selection if there is only one)

## The solution should:

 * define the storage location for namespace configuration (probably a Model per App)
 * define a recommended place to put the UI for namespace specific configuration (CMS Toolbar? Somehow integrate in *Advanced Page settings*?)
 * show good practices how to build querysets/managers that make it easier to work with models filtered by namespace
 * possibly introduce changes to Django CMS that prevent the same Apphook from being added in multiple places, if it does not explicitly state that it supports this

## Recommended Approach:

Create a Newsblog Application based on aldryn-news and aldryn-blog to find out all the things that need to be covered for a clean solution. Then extract that solution into a re-usable library that makes it simple to implement in other applications.

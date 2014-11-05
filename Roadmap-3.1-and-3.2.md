[Discussion on the django CMS developers email list](https://groups.google.com/forum/#!topic/django-cms-developers/Cy7f7W9ARiY)

This is a draft document, not a final roadmap.

# django CMS 3.1

## Key principles and aims

* consolidate progress made in 3.0
* establish a safe, solid base for future more ambitious work
* maintain maximum backwards compatibility for third-party applications
* re-engage 2.x users who feel alienated, improve upgrade path from 2.x
* identify and tidy loose ends
* identify and soften pain points

## Milestones

* [ ] create new user-facing (not developer-facing) documentation - where, how, format, scope?
* [ ] overhaul developer documentation - four sections and distinct styles:
    * introduction/tutorial (example: add and configure a menu in your CMS template)
    * how-to guides (example: create a custom menu modifier)
    * topics (example: explanation of the menu system's concepts, internals and endpoints)
    * technical reference (example: the menu system templatetags and APIs)
* [x] implement treebeard in place of Django MPTT; implemented in #3458
* [ ] identify API issues/implement improvements
* [ ] implement frontend tests
* [ ] discuss better placeholder editing experience

### Proposed improvements in 3.1

* [ ] Homographs in slugs (#3548, #3547)
* [ ] History / Undo redo issues (#3949 and linked issues)
 
# django CMS 3.2

## Key principles and aims

* to move on from the platform defined by 3.1 with more ambitious development

## Milestones

* [ ] create a new menu system [Discussion](https://groups.google.com/d/msg/django-cms-developers/4DysrNgkBL4/T21ZDMzDhsMJ)
* [ ] abandon the old django CMS plugin table naming; *yakky*: this can be actually dropped in 3.1 as 3.0 already advertises this. We can also add in 3.0 this code https://github.com/stefanfoulis/cmsplugin-filer/blob/develop/cmsplugin_filer_utils/migration.py#L4 to help people rename plugin tables

# django CMS 3.1

## Key principles and aims

* consolidate progress made in 3.0
* establish a safe, solid base for future more ambitious work
* maintain maximum backwards compatibility for third-party applications
* re-engage 2.x users who feel alienated, improve upgrade path from 2.x
* identify and tidy loose ends
* identify and soften pain points

## Milestones

* [x] create new user-facing (not developer-facing) documentation - where, how, format, scope?
* [x] overhaul developer documentation - four sections and distinct styles:
    * introduction/tutorial (example: add and configure a menu in your CMS template)
    * how-to guides (example: create a custom menu modifier)
    * topics (example: explanation of the menu system's concepts, internals and endpoints)
    * technical reference (example: the menu system templatetags and APIs)
* [x] implement treebeard in place of Django MPTT; implemented in #3458
* [ ] identify API issues/implement improvements
* [ ] implement frontend tests
* [ ] agree on a better placeholder editing experience solution
* ecosystem applications
    * [x] https://github.com/aldryn/aldryn-apphooks-config
    * [x] https://github.com/aldryn/aldryn-blueprint

### Proposed improvements in 3.1

* [ ] Homographs in slugs (#3548, #3547)
* [ ] History / Undo redo issues (#3949 and linked issues)
* [ ] Fix inconsistent state when adding a plugins fails (#3491 and linked issues)
* [ ] sane-add plugin https://github.com/divio/django-cms/pull/3804
* [x] limited reversion refactoring https://github.com/yakky/django-cms/tree/future/reversion_30 and https://github.com/yakky/django-cms/tree/future/reversion_31
* [x] toolbar UX refactoring https://github.com/yakky/django-cms/tree/future/toolbar_refactoring
* [x] render_uncached_placeholder templatetag
* [ ] copy-site command
* [x] Plugin ordering when publishing / copying plugins https://github.com/divio/django-cms/issues/3637
* [ ] Page redirection issues when switching live/draft - logged in / logged out https://github.com/divio/django-cms/issues/3772 
* [ ] Reversion issues https://github.com/divio/django-cms/issues/3494

# Details

### use of treebeard

django-mptt has been replaced by django-treebeard. While this is mostly transparent for the end users as migrations handle the schema/data transition.
As this changes fundamental behavior of the current codebase, proper live tests are needed to complement automated testsuite.

status : merged.

backward incompatibility issues: Some

### aldryn-blueprint

Changes to core are minor additions to the toolbar API to allow adding more "clipboard-like" items; these may potentially become public API.

status : merged. docs (limited to some public API additions) needed.

backward incompatibility issues: None


### aldryn-apphooks-config

New public API to define per-namespace apphook configuration. Core changes only defines the public API and changes to the Advanced settings form to add the UI for this.

Actually released as part of 3.0.12

An implementation of this API is https://github.com/aldryn/aldryn-apphooks-config (feature complete, tests and docs needed).

status : merged. docs (limited to some public API additions) needed.

backward incompatibility issues: None

### limited reversion refactoring

This is only an internal refactoring to allow integration with better reversion interface (developed externally). Only private API. Extensive reversion work is suggested in 3.2

status : merged.

backward incompatibility issues: None

### toolbar UX refactoring

Based on some divio internal UX study has been implemented a minor change to Live / Draft switch (step 1). Further changes by Nephila need implementation and proper testing (may not be ready for 3.1) (step 2).

status : merged.

backward incompatibility issues: None

#### render_uncached_placeholder templatetag

status : merged

backward incompatibility issues: None


#### render_uncached_placeholder templatetag

status : merged

backward incompatibility issues: None


#### copy-site command

Copies page from one site to another defined in the same project

status : feature complete. Needs tests/docs

backward incompatibility issues: None


### Simplify loading of view restrictions in the menu [#1558]

Community proposed: simplified and quicker loading of view restrictions.

status: merged

backward incompatibility issues: None

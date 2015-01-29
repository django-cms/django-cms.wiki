# django CMS 3.1 roadmap

## Must-have

### aldryn-blueprint

Changes to core are minor additions to the toolbar API to allow adding more "clipboard-like" items; these may potentially become public API.

branch: https://github.com/yakky/django-cms/tree/future/blueprint_30 / https://github.com/yakky/django-cms/tree/future/blueprint_31

status : feature complete. tests needed. docs (limited to some public API additions) needed.

backward incompatibility issues: None


### aldryn-apphooks-config

New public API to define per-namespace apphook configuration. Core changes only defines the public API and changes to the Advanced settings form to add the UI for this.

An implementation of this API is https://github.com/aldryn/aldryn-apphooks-config (feature complete, tests and docs needed).

branch: https://github.com/yakky/django-cms/tree/future/appspaced_apphooks

status : feature complete. The whole Advanced settings form needs proper test coverage. Docs needed.

backward incompatibility issues: None


### sane-add plugin

Huge improvements of the way plugins are created. No more **empty** plugins!

branch: https://github.com/ojii/django-cms/tree/sane-add-plugin

status : feature complete. tests complete (but failing). docs complete.

backward incompatibility issues: limited to custom plugins which fiddle with ``get_form`` and rely on ``cms_plugin_instance``

### limited reversion refactoring

This is only an internal refactoring to allow integration with better reversion interface (developed externally). Only private API. Extensive reversion work is suggested in 3.2

branch: https://github.com/yakky/django-cms/tree/future/reversion_30 / https://github.com/yakky/django-cms/tree/future/reversion_31)

status : feature complete. pure internal refactoring, no addition test / doc needed.


### toolbar UX refactoring

Based on some divio internal UX study has been implemented a minor change to Live / Draft switch (step 1). Further changes by Nephila need implementation and proper testing (may not be ready for 3.1) (step 2).

branch: https://github.com/yakky/django-cms/tree/future/toolbar_refactoring

status : step 1 - feature complete

backward incompatibility issues: None


### meta tags

Outline of a best practice to implement meta tags (not limited to SEO tags) in django CMS. Implementation mostly out of core. Documentation in core.

branch: None

status : draft spec (yet to be published)

backward incompatibility issues: None


### minor features

#### render_uncached_placeholder templatetag

status : feature/tests/docs complete

backward incompatibility issues: None


#### copy-site command

Copies page from one site to another defined in the same project

status : feature complete. Needs tests/docs

backward incompatibility issues: None


## Might be

### Homographs issue [#3548]

Problem with homographs in different language

status: proposal, discussion needed.

backward incompatibility issues: Yes (and tricky one to properly warning about) because this will change the behavior in case slug and language does not match; but current implementation is broken from a logical POV


### django-app-manage instead of develop.py [#3706]

manage.py power into django CMS test / running suite

status: almost working branch

backward incompatibility issues: None


### Simplify loading of view restrictions in the menu [#1558]

Community proposed: simplified and quicker loading of view restrictions.

status: very old code that need to be heavily rewritten before merge.

backward incompatibility issues: None


## Discussion needed

### Integrate plugins as buttons in ckeditor

Community proposed: allow a plugin to define a button to be added to ckeditor toolbar instead of cmsplugins dropdown in djangocms-text-ckeditor

status: POC ready, core dev approval requested before proceeding

backward incompatibility issues: None


## Known major issues

### Plugin ordering when publishing / copying plugins [#3637]

### Touch capable UI [#3796]

### Page redirection issues when moving / deleting pages [#3722]

### Reversion issues [#3494]

This should be limited, infact. But I think that currently reversion implementation is suboptimal and scattered around the code. A refactoring would be needed to consolidate the current implementation and check how to improve it.
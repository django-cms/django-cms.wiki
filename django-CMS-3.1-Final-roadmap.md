# django CMS 3.1 roadmap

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

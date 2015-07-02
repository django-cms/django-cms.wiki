# Next meeting

## Thursday, 2nd of July, 2015

Present: Angelo, Christian, Iacopo, Martin, Daniele, Paulo

Apologies: 

### Discussed
* Should we continue support (updates etc) of django CMS 3.0 now that we are working on 3.2?
  * Iacopo: no strong opinions
  * Paulo: should keep it for now
  * Angelo: Aldryn still uses 3.0, so let's keep support
  * Christian: let's maintain 'soft' support for 3.0.x - support it in practice if not officially
  * **conclusion**: continue to support 3.0.x until the release of 3.2; thereafter updates will be considered on a case-by-case basis, with security updates a priority

* Should we continue support for Django 1.6?
  * **conclusion**: django CMS 3.2 will be the last version that supports Django 1.6 

* What to do about inconsistent file naming: 'menu.py' vs 'cms_apps.py', 'cms_plugins.py', 'cms_appconfig.py'?
  * Daniele: but menus is a different application from django CMS (``cms``)
  * Iacopo, Angelo, Martin: practicality beats purity, let's make things simpler
  * **conclusion**: let's rename for consistency

* button-style plugin in text plugin
  * use buttons to insert plugins, rather than the existing drop-down menu
  * **conclusion**: let's go for it

* should applications in the ecosystem that use Apphooks be encouraged to provide a default config?
  * Daniele: asking users (especially new users) to create an ``app_config`` in order to create their first News article etc is an annoying obstacle, so we should encourage authors of applications that use Apphooks to provide default configs
  * Christian: this can't be enforced across the ecosystem
  * **conclusion** key applications under the authority of django CMS core developers *should* follow this rule, and the practice should be documented

* We've decided that aldryn-apphook-reload has proven to be stable enough to be added to the CMS core. In the short-term, djangocms-installer will add an option to install it during normal CMS installation, medium term, this option will become default and longer term (v3.2), aldryn-apphook-reload will become part of CMS core.

* Pages / Plugin export status update
  * Iacopo: report on the progress of the Blueprint system
  * Martin: Blueprints is key for 3.2
  * Christian: must be fully ready before public release

### Agenda topics:

* Creation of new 3.2 branch, what does this mean for 3.0.x?
* Proposal to adopt 'cms_menus.py' from 'menu.py' and 'cms_apps.py' from 'cms_app.py' to match pattern of 'cms_plugins.py' and 'cms_appconfig.py', et al.
* button-style plugin in text plugin: https://github.com/divio/djangocms-text-ckeditor/pull/197
* should applications in the ecosystem that use Apphooks be encouraged to provide a default config?
* Pages / Plugin export status update


# Previous meetings

## Wednesday, 27th of May, 2015
Present: Angelo Dini, Christian Bertschy, Daniele Procida, Dmytro Shpakovskyi (guest), Iacopo Spalletti, Martin Koistinen, Stefan Foulis

Apologies: Benjamin Wohlwend, Jonas Obrist, Patrick Lauber, Paulo Alvarado

* Progress reporting of a workflow performance testing brenchmarking tool
* Discussion about suitability of the above-mentioned benchmarking tool for other types of testing
* Discussion around clarifying our versioning strategy with respect to some of the performance-related changes in the pipeline. Summary:
  * Non-UX-changing, non-breaking changes can go in the next point release as they are ready. (I.e., 3.x).
    * Minification/compression of **existing** assets (no-brainer);
    * Replacing jQuery with Zepto (possibly, we should open this up to community discussion);
    * Non-workflow changing changes like using JSON-based partial updates rather than whole-page reloads (possibly, if we can keep the workflow differences to an absolute minimum);
    * "Sane plugins" (this will have a relatively tiny impact on UX, but is mostly a bug-fix!);
  * Changes which "significantly" alter our UX/workflow are likely to go in a major release (I.e., x.0).
    * Decoupling of the Structure mode rendering from the Preview mode rendering (this will very likely have a significant impact on workflows, thus, major release);
* Discussion about planning in gradual improvements to the UI through point-releases (E.g., 3.x) so as to steadily improve the **look** of the CMS. Significant changes to the UX still to be reserved for major releases.
* Discussion about anyone making commits should be diligent about ensuring that PRs are only added to appropriately versioned releases in accordance with the above.
* Discussion about how staying true to the above will help make the evolution of the CMS clearer to the wider community and the end-result should be that we advance the CMS faster (both in terms of quality/features and version numbers)


## Wednesday, 13th May, 2015

### Proposed agenda topics:

* 3.0.13 / 3.1.0 - \o/
* 3.0.x - Support branch
* 3.1.x - Main branch
* 3.2 - The future
  * Performance for Content Managers
    * Benchmarking
    * Simple creation flow (inspired by Intranet + integration of page types in flow)
  * Integration and optimisation of blueprint
  * Rationalized template tags

## Tuesday 7th April 2015

### Discussed

* 3.1 release documentation (Daniele)
  * https://github.com/divio/django-cms/issues/3152
  * https://github.com/divio/django-cms/issues/3335
* frontend test server to assist developers (Paulo)
## Thursday 11th March 2015

### Agenda

* explanation of new timed release schedule for django CMS
* release of 3.1
* clarification of role of technical board/core team
* django CMS at DjangoCon
* AOB

## Wednesday 4th March 2015

## Wednesday 25th February 2015

## Wednesday 18th February 2015

## Wednesday 11th February 2015

Present: Martin Koistinen, Daniele Procida, Jonas Obrist, Stefan Foulis, Iacopo Spalletti, Tom Berger

Apologies: Paulo Alvarado

Discussions:

* Documentation - some outstanding docs required; Daniele to pick up from GitHub.

* 3.0.10 release and blockers - Jonas to investigate issue https://github.com/divio/django-cms/issues/3630

* Encouraging users to explore new/undocumented JS capabilities - Martin will discuss with users in the community, with appropriate caveats.

* Discussed release checklist: http://checklists.ojii.ch/template/ojii/django-cms-release/

## Thursday 29th January 2015

Present: Angelo Dini, Martin Koistinen, Stefan Foulis, Christian Bertschy, Daniele Procida, Tom Berger

Apologies: Iacopo Spalletti

Discussions:

Proposal to invite Paulo Alvarado to join the board: accepted

Agreed to hold our next meeting at 15.00 CET (date to be decided) to make attendance feasible for both Paulo and Jonas

Agreed to be part of events at DjangoCon Europe 2015:
* introductory tutorial on open day 31st May (Kim?)
* CMS panel discussion (previously discussed with Iacopo)
* django CMS advanced tutorial/clinic 4th June
* django CMS sprint 4th/5th June

## Wednesday 17th December 11:30 CET

Present: Angelo, Martin, Stefan, Daniele

* apphooks fallback (see #3631): From a first POC patch it should be doable without much work
  * discuss whether include in 3.0: it looks more a bugfixing than a feature
  * outcome: postponed
* test suite issue https://github.com/divio/django-cms/issues/3675 and  https://groups.google.com/forum/#!topic/django-cms-developers/7qzZ0PxwqoE
  * outcome: Martin and Daniele to continue investigating; Daniele to produce clearer documents

## Thursday 11th December

Agenda

Present: Angelo, Iacopo, Martin, Stefan, Daniele

* [[meta tags | Proposal:-meta-tag-standards]]
  * outcome:
    * agreed that we should adopt a best-practice
    * we'll look at https://github.com/nephila/django-meta-mixin as a solution
    * an application implementing this will be presented for consideration in due course
* [[ better support for application namespaces | spec:-namespaced-apphooks ]]
  * outcome:
    * mkoistinen will have a look at the existing (broken?) feature of managing apphooks and look at clarifying our use of language around the topic to avoid confusion;
    * yakky will be working on a proof-of-concept, instantiatable app for apphooking where each instance will have a different configuration, possibly using code/techniques and/or lessons-learned from https://github.com/ella/django-appdata.
* AppHooks change without server restart
  * outcome: discussion requires involvement of Jonas
* App Ecosystem: generic support for draft/publish and revisions. Recommended multilingual approach.
  * outcome: Daniele and Tom Berger (Divio) are looking at this, will report back
* AOB

## Wednesday 3rd December 2014

Agenda

* [[django CMS roadmap | Roadmap ]]
* [[meta tags | Proposal:-meta-tag-standards]]
* [[ better support for application namespaces | spec:-namespaced-apphooks ]]
* AppHooks change without server restart
* App Ecosystem: generic support for draft/publish and revisions. Recommended multilingual approach.
* placeholder admin [[ email thread | https://groups.google.com/d/topic/django-cms/gIqfSi0Z_CI/discussion ]] and Angelo's solution
* code standards: spaces vs tabs in HTML/JS; squash incorrect commits 
* AOB

## Wednesday 5th November 2014

Informal dicsussion

Agenda:

* technical board
* django CMS roadmap
# Next meeting

* issue assignment to non-core users of the django-cms github repo: seems github recommends splitting it up into 2 repos to achieve that :-( https://help.github.com/articles/issues-only-access-permissions/

# Previous meetings

## Wednesday 17th December 11:30 CET

* apphooks fallback (see #3631): From a first POC patch it should be doable without much work
  * discuss whether include in 3.0: it looks more a bugfixing than a feature
* test suite issue https://github.com/divio/django-cms/issues/3675 and  https://groups.google.com/forum/#!topic/django-cms-developers/7qzZ0PxwqoE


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
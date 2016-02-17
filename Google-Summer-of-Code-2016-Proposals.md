# Google Summer of Code 2016 - Project Ideas

The django CMS community is applying for the [Google Summer of Code](https://developers.google.com/open-source/gsoc/) initiative for summer 2016 - inviting students to contribute to the CMS as their summer placement.

This document collects several proposals from veteran CMS contributors that could be worked on by students and completed over the summer, with mentorship from members of the development team.

## Permissions System Improvements

**Level**: Advanced

Have a deep look into the django CMS permission system and simplify it for better user experience.
You will test the current workflow thoroughly and work together with the core developers on a simplified concept.


## Enhanced text editing

**Level**: Intermediate

Improve how content is displayed in the interactive WYSIWYG editor to provide a tighter "What you see is what you get" experience with more accurate immediate feedback to the user.


## Voice Editing

**Level**: Intermediate

Make it possible to edit CMS content and structure by issuing voice commands (using the browser's text-to-speech engine).


## Accessibility Cleanup

**Level**: Intermediate

Make sure all components of the CMS are fully compliant with current accessibility standards (or have compliant alternatives).


## Plugin Builder

**Level**: Advanced

Create a plugin where the user can build their own plugins directly in the CMS. Users can define input fields and the template output to dynamically create content. The UI should be available in the Django admin. Creating those plugins shouldn't require any Python / Django knowledge.


## Automated Testing Improvements

**Level**: Beginner

Increase the coverage of the automated test suite and optimize existing tests.


## Deeper integration of translation services into the CMS

**Level**: Advanced

Extend the ideas of gettext into CMS structures (pages/plugins). Provide a management command that, given a language, export all textual content from plugins from all pages of a source language into gettext-compatible .po files (along with meta-data required to indicate which plugin the text came from) for sending to a translation service of choices (Transifex, et al). Also provide management commands that can then write the resulting, translated text into the corresponding plugins in the destination languages. Care must be taken, in typical gettext fashion, to preserve overridden translations for destination languages when a user corrects something in a plugin (we don't want to undo human translations with machine-translations, etc).


## Developer Reporting and Logging

**Level**: Intermediate

Improve the extension registration systems in django CMS, so that rather than failing silently they provide output in the console to assist the developer. This could be accompanied by management commands to provide similar reports.


## Menu System Improvements

**Level**: Advanced

Improve and optimize the django CMS menu system; Simplify the API for template developers. Many components, including third-party addons, use the menu system - any changes will need to provide backwards-compatibility with existing APIs.
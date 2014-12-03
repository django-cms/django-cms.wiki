# Why

 A consistent coding style through out a code base arguably makes it easier for everyone to read the code. This is of special importance considering that a lot of code is written once, and then read many many times, often a long time after it was written.

Specifically on the code line length one could argue that as a line gets longer, it tends to get harder to parse (because there is more data to parse). By logically breaking that line into multiple lines, either by using parenthesis or multiple assignments/calls, parsing that line should become easier.

# What

These are my suggestion based on my experience from work where they really help keeping our massive codebase maintainable.

* Strictly enforced coding standard. This should be checked by continuous integration and changes that break it, should be rejected.
* Strict line length limit (that can be bypassed in specific cases, such as very long import names such as ``from some.python.package.with.a.very.deeply.nested.module.with.many.sub.modules import AnObjectWithALongName``, but these bypasses have to be explained and should be avoided if possible)
* Strict import order. Standard library first (alphabetically), blank line, 3rd party libraries (Django, ...), blank line, django CMS/menus imports.
* Strict blank line strategy: Two lines between functions/classes, One line between methods. 
* Import one thing per line (``from a import b``, ``from a import c`` instead of ``from a import a,b``)

In general, use ``pyflakes``. Migration modules are ignored.

# How

Let's take an example line from our code base which is currently at 160 characters:

        build_button = self.driver.find_element_by_css_selector('.cms_toolbar-item-cms-mode-switcher a[href="?%s"]' % get_cms_setting('CMS_TOOLBAR_URL__BUILD'))

This can easily be re-written as:

        build_button = self.driver.find_element_by_css_selector(
            '.cms_toolbar-item-cms-mode-switcher a[href="?{0}"]'.format(
                get_cms_setting('CMS_TOOLBAR_URL__BUILD')
            )
        )

In general, when within parenthesis in Python you can freely line break. You can concatenate strings by wrapping them in parenthesis if neccessary too like so:

    myvar = (
        'first bit '
        'second bit'
    )

Many of these things can be made very easy with the help of your editor/IDE. PyCharm and a lot of other editors have pyflakes plugins and ways to refactor code to match a coding standard, or at least highlight parts of code that are not up-to-spec.

This wouldn't be an overnight change of course, as the current code base needs to be brought up-to-date anyway. So there would be a period where new code would be required to meet the coding standards, but old code might not all be up-to-spec yet.
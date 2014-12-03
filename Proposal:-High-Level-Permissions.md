# Why

Currently, managing permissions for users can be a confusing and difficult task for site operators. 

# What

Add high level permission groups for django CMS:

* Site Operator: Has access to all CMS tools and plugins. Can create, move, edit, delete pages/plugins.
* Content Editor: Can only edit plugins and page attributes. Cannot delete, move or create pages/plugins. Cannot access Structure Mode
* Reviewer: Can only view draft pages, but not edit them. (Alternatively: Can also publish pages)

# How

???
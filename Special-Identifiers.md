Special identifiers are provided as a separate,
optional module - `custom_breadcrumbs_identifiers`. At present, this module
provides the following identifiers:

`<none>`              - Produces a plain text crumb. This identifier should not
                      be used with the pipe (|) symbol.
`<pathauto>`          - Cleans the given path using your pathauto replacement
                      rules.
`<book-hierarchy>`    - Provides crumbs for each parent node of a book page.
                      Whatever is placed in the corresponding position of the
                      title area will be ignored. It should not be used with
                      the pipe (|) symbol.
`<page-title>`        - Provides a plain text crumb using the page title. Whatever
                      is placed in the corresponding position of the title area
                      will be ignored. It should not be used with the pipe (|)
                      symbol.
`<menu-parent-trail>` - Produces crumbs for each parent item for the given path.
                      The title information for this line will be ignored
                      because the menu link titles are used. If a path is not
                      provided following the pipe (|) symbol, the current path
                      with be used.

Additional special identifiers can be developed and added by contributed
modules that implement hook_cb_identifier_list(), to provide a description of
the identifer, and hook_cb_identifier_values(), to prepare the appropriate
crumb items. See the custom_breadcrumbs_identifiers.module for examples of
how to do this.

Identifiers should be added to the paths area in the following format:
identifier|path. To be recognized, the identifier must be enclosed in angular
brackets, and proceed any part of the path:

For example: `<pathauto>|[ogname-raw]`

Note that not all identifiers require the use of |path.
Custom breadcrumbs has many features which are available through optional
modules in the custom breadcrumbs package. The base module, required by all the
others, is still custom_breadcrumbs. This module handles custom breadcrumbs based
on node type as described above. The optional modules can also be
installed to provide custom breadcrumbs in a variety of situations.

* **custom_breadcrumbs_views** provides custom breadcrumbs on views pages.
   Once this module is enabled, a new "Views" tab will appear at
   admin/structure/custom_breadcrumbs. To add a views page breadcrumb, click on
   the tab and then select the view from list of available views. Fill in the
   visibility, title and paths sections as described above, and your breadcrumb
   should appear on your views page. Note that token substitution is possible
   with global and user tokens only. The $view object is available for use in
   the php_visibility section.

* **custom_breadcrumbs_paths** provides custom breadcrumbs on nodes and views at
   a specified path (url). Once this module is enabled, a new "Path" tab will
   appear at admin/structure/custom_breadcrumbs.  To add a breadcrumb for a node
   or a view at a specific path, just enter the Backdrop path in the Specific
   Path section. Fill in the visibility, title and paths sections as
   described above, and save the breadcrumb. Now your breadcrumb should appear
   on the node or view at the specific path that you selected. Note that custom
   breadcrumbs does not check the validity of the entered path. When entering a
   path for a particular language (see below), do not specify the two-letter
   language prefix. Custom breadcrumbs will assume the correct prefix according
   to the selected language. To use '*' as a wildcard, go to custom breadcrumbs
   configuration page at admin/config/user-interface/custom-breadcrumbs and
   select the 'Use wildcard pattern matching in paths' option in the advanced
   settings section. When this option is enabled, the breadcrumb that best
   matches the path will be selected. The best match is determined by the depth
   at which the first wildcard appears. For example, if the path is
   path/to/some/content and breadcrumbs have been defined for path/to/* and
   path/to/some/*, the latter will be chosen as the best match.

* **custom_breadcrumbs_taxonomy** provides custom breadcrumbs on taxonomy term
   pages, views, and for nodes that are assigned a taxonomy vocabulary or term.
   Once this module is enabled, two new tabs will appear appear at
   admin/structure/custom_breadcrumbs: Term and Vocabulary. Breadcrumb
   generation can be handled in two different ways. If 'use the taxonomy term
   hierarchy' is checked at custom breadcrumbs configuration page, then
   breadcrumbs will be generated similarly to the taxonomy_breadcrumb.
   Otherwise, breadcrumb generation will be according to the standard custom
   breadcrumbs approach.

   In taxonomy breadcrumb mode, the breadcrumb trail is automatically
   constructed based on the taxonomy term hierarchy:
   `[HOME] >> [VOCABULARY] >> TERM >> [TERM] >> [TITLE]`. In this mode the
   breadcrumb titles are the term and vocabulary names. The paths these titles
   are linked to can be assigned via the Term and Vocabulary tabs at
   admin/structure/custom_breadcrumbs. Providing a path for a vocabulary will
   enable the [VOCABULARY] portion of the breadcrumb.  The path for a term can
   similarly be set, but if one is not provided the default taxonomy/term/tid
   (where tid is a number, the taxonomy term id) will be used. Select the types
   of nodes to include or exclude at the custom breadcrumbs configuration
   settings page. The option to add the node title at the end of the breadcrumb
   trail can also be enabled on that page. There is also an option to append
   the current taxonomy term to the breadcrumb on taxonomy term pages
   (defined to be any page with backdrop path */taxonomy/term/*).

   In the standard custom breadcrumbs mode, you can provide the titles and paths
   for constructing the breadcrumb trail on nodes that have defined taxonomy
   terms. Note that if a node has more than one term, the lightest term in the
   lightest vocabulary with a defined custom breadcrumb will be used.

   _Note: do not use this module and the taxonomy_breadcrumb module at the same 
   time._ Custom_breadcrumbs_taxonomy has extended the functionality of
   taxonomy_breadcrumb, so that module is not needed if you are using
   custom_breadcrumbs.

   While at `admin/config/user-interface/custom-breadcrumbs` go ahead and enable
   any additional taxonomy breadcrumb options that suits your needs. If you are
   using views to override taxonomy term pages, then be sure to enable the
   "Use taxonomy breadcrumbs for views" option.

* **custom_breadcrumbsapi** provides a simple api that allows custom breadcrumbs to
   be defined for module pages implementing the api. Module developers need to
   provide a modulename_custom_breadcrumbsapi() function that returns an array
   containing the names of the module pages for which custom breadcrumbs may be
   defined.

   The following is an example that could be used with the forum module.

```php
   /**
    *  Implementation of hook_custom_breadcrumbsapi().
    *  Allow custom breadcrumbs for the following module pages.
    */
   function forum_custom_breadcrumbsapi() {
     return array('forum listing');
   }
```

   Then, in the callback functions for each of those pages, the following line
   must be inserted within the function (preferably after defining $breadcrumb
   but before setting the breadcrumb):

   `backdrop_alter('breadcrumb', $breadcrumb, 'module_page_name');`

   Continuing with the forum module example, 'module_page_name' would be
   replaced with 'forum listing'.

   `custom_breadcrumbsapi` can also provide custom breadcrumbs for modules
   implementing theme templates (e.g. files ending in .tpl.php). To add a
   custom breadcrumb when a specific theme template file is called, click
   on the module page tab at admin/structure/custom_breadcrumbs. Select the
   template file from the list of theme templates (determined from the
   theme registry). Then fill in the usual custom breadcrumbs information
   such as titles as paths. If using a php snippet for breadcrumb visibility
   or to specify titles and paths (see below), you have access to the template
   variables through $variables, an associative array defined by the module
   providing the template. See the documentation in the template file for
   details. For example, if a template file uses the variable $foo, then
   access to that variable would be through $variables['foo'].
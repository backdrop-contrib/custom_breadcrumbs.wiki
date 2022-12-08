## Summary

* Enable the module and any option submodules (see below for details)
* Assign 'administer custom breadcrumbs' permission to those roles that should
   be allowed to add/edit/delete custom breadcrumbs.
* Assign 'use php in custom breadcrumbs' to roles that should be allowed to use
   php to determine breadcrumb visibility.
* Go to **Configuration > User Interface > Custom breadcrumbs Settings** to select
   the 'Home' breadcrumb text and possibly other global settings.
* Don't forget the breadcrumb settings (if any) at the
   **admin/appearance/settings/[THEME]** page!
* Go to **Structure > Custom breadcrumbs** to add new breadcrumbs
* To add a breadcrumb, click on one of the tabs at the top of the page. For
   example, click 'Node' to create a custom breadcrumb based on node type.
* Fill in the required information for the breadcrumb (varies depending on
   breadcrumb type, see below).
* For the titles, put each "crumb" one line after another (There is no need to
   put in "home")
* (optional) For each crumb title you can specify a title attribute ("tooltip")
   to add to the link. Separate the crumb title and the title attribute with a
   pipe (|) symbol:
```
   Item 1
   SubItem A|Title attribute for SubItemA (optional)
   SuperSubItem X
```
* For the paths, put the path to each crumb starting after the domain name.
   Don't include a leading or trailing slash.
```
   item1
   item-1/subitem-a
   item-1/subitem-a/supersubitem-x
```
* Click save to save the breadcrumb
* Visit the page and your breadcrumb should appear!

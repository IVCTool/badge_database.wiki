# Background

All functions related to creating badges and editing their properties are found in the administrator's interface.  This interface is accessed from the admin menu in the WordPress site from menu called "BadgeDB Plugin".  An interface to edit each table in the database is attached as a sub-menu.

## How the menu works

As for the public interface, the admin menu is added to WordPress with hooks.  The main plugin class defined in:

`badgedb-plugin/includes/class-badgedb.php`

sets up the hook for the top level of the menu in the function:

`private function define_admin_hooks()`

Only the top level of the menu is defined here because of the way the boilerplate code is structured, and the way WordPress functions.  In order to add a sub menu to the top level you need to know what the value of the hook is, and that is returned by the WordPress API call 'add_submenu_page()', and since WordPress is stateless between requests, adding a getter for the hooks for the submenus is awkward and convoulted.

Instead, the submenus are all setup and registered with WordPress within the function that WordPress will call to create the top level.  The function in class-badgedb.php that does this is:

`private function define_admin_hooks() {`   
`      ...  `   
`      $this->loader->add_action('admin_menu', $plugin_admin, 'add_admin_menu');`   
'}`  

Whats happening here is that WordPress is being told to call the "add_admin_menu" function found in the instance of the admin class of the plugin.  You can find this in:

`badgedb-plugin/admin/class-badgedb-admin.php`

If you take a look at that function you will see that the first thing that happens is the top level of the menu is defined by calling the WordPress API call "add_menu_page()'.  After that each submenu is added by doing two things:
1. Calling the WordPress API call "add_submenu_page()", which returns a hook;
2. Calling the WordPress API function "add_action()" in order to add a hook to pre-process the page before it is shown.

The pre-processing is how the forms on the individual pages are processed.  They call themselves to process the form input and the pre-processing page decides what needs to be done.

## How the pre-processor works
TODO
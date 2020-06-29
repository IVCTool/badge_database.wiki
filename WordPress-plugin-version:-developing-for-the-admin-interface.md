# Background

All functions related to creating badges and editing their properties are found in the administrator's interface.  This interface is accessed from the admin menu in the WordPress site from menu called "BadgeDB Plugin".  An interface to edit each table in the database is attached as a sub-menu.

_**This document does not try to lay out every detail, and it assumes you are already familiar with the interface and can use it to modify the database tables.**_

## How the menu works

As for the public interface, the admin menu is added to WordPress with hooks.  The main plugin class defined in:

`badgedb-plugin/includes/class-badgedb.php`

sets up the hook for the top level of the menu in the function:

`private function define_admin_hooks()`

Only the top level of the menu is defined here because of the way the boilerplate code is structured, and the way WordPress functions.  In order to add a sub-menu to the top level, and have it pre-processed, you need to know what the value of the hook is.  Te hook is returned by the WordPress API call 'add_submenu_page()', and since WordPress is stateless between requests, adding a getter for the hooks for the submenus is awkward and convoluted.

Instead, the submenus are all setup and registered with WordPress within the function that WordPress will call to create the top level.  This has the advantage of being both easier to do, and easier to understand when modifying a menu.  The function in class-badgedb.php that does this is:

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

## How the forms and pre-processors work

As mentioned earlier, each menu page has the interface required to modify one table in the badge database.  What PHP actually gets called can be found by looking at the admin menu definition in class-badgedb-admin.php.  For example, the menu page for the requirements category table is defined like this (this code is in add_admin_menu() function of the admin class):

`//the admin sub menu for editing the requirement catagories.`     
`$hook = add_submenu_page(`     
`               'badgedb-plugin-admin-menu',`     
`               'Edit Requirement Catagories',`     
`               'Requirement Catagories',`     
`               'manage_options',`     
`               'badgedb-plugin-admin-menu-sub-reqcat',`     
`               array($this, 'badgedb_admin_submenu_reqcat_page'), `     
`               3);`     
`add_action('load-' . $hook, array($this, 'badgedb_req_cat_page_submit'));`     

The add_submenu_page() WordPress API call sets up the sub-menu and attaches it to the top-level menu page for our plugin.  The second to last parameter tells WordPress what function to call to show the page.  In this case, the current object (an instance of BadgeDB_Admin) and its function badgedb_admin_submenu_reqcat_page.  That function looks like this:

`	public function badgedb_admin_submenu_reqcat_page() {`     
`		include( plugin_dir_path(__FILE__) . 'partials/badgedb-requirements-catagories-page.php');`     
`	}//end function`     

As you can see, all it does is include a PHP script.  That script is a mixture of HTML and PHP that creates the page elements for editing and creating requirement categories.  As required by WordPress the result is a `<div>` tag enclosing the forms and other page elements.

At the top of the generated HTML is some page header information, followed by a form to create a new category, and finally, another PHP include statement to generate the edit/delete forms for all existing requirement categories in tabular form.  The second include is there since the table generation code is really a separate component and it makes the basic menu page code much easier to read.

If you look at the form declaration in `badgedb-plugin/admin/partials/badgedb-requirements-catagories-page.php` you will see that the form action is defined as:

`<form action="<?php menu_page_url('badgedb-plugin-admin-menu-sub-reqcat') ?>" method="post">`   

The function menu_page_url() is a WordPress API call that takes our menu "slug" (another WordPress term - see the code snippet above to see where it came from) and generates a URL that will work with WordPress.  Due to the way WordPress works you cannot directly type a URL here.

**_NOTE:_** _if files will be uploaded from the form you must include `enctype="multipart/form-data"` to the opening `<form ...>` tag._

Now, after all that where is the code to actually process the form submissions?  Well, that is where the pre-processing action comes in, and this is defined by this line of code from the earlier code snippet:

`add_action('load-' . $hook, array($this, 'badgedb_req_cat_page_submit'));`   

This particular syntax for add_action() is required to set up a pre-processor hook, and can be found in the WordPress developer documentation.  The middle parameter "$hook" comes from the add_submenu_page() call, and the array parameter at the end tells WordPress to once again use the running instance of the admin class and call the badgedb_req_car_page_submit() function.  As for the menu page, this function simply includes a PHP script containing all the logic required to process the forms on the requirement categories menu page.  This code can be found here:

`badgedb-plugin/admin/partials/badgedb-requirements-formproc.php`    

Please take a look at how that page is written to see how it's done.  There is some error checking at the beginning, followed by a separate include for each type of form found on the menu page.  There are three kinds of forms (new, edit, delete) each with a hidden form variable called "whichform" that is used to include the particular form processor needed.

## How to add a new sub-menu page to the badgedb menu

Adding a new page is how you can add documentation or functionality to the admin side.  To do this:

1. Create a new php script in badgedb-plugin/admin/partials that will be displayed as your menu page.  Look at the existing scripts ending in 'page.php' for examples of how this should be done.
2. Create a new function in badgedb-plugin/admin/class-badgedb-admin.php to display the page.  This function should basically just include the script you created in step 1.
3. Modify the add_admin_menu() function of badgedb-plugin/admin/class-badgedb-admin.php to add the item to the WordPress menu.  Follow the examples that already exist and use your new function from step 2 in the second last argument to the add_submenu_page() call.

If the new page doesn't contain any forms or other elements that might require pre-processing you're done.  Otherwise continue:

4. Create a new PHP script in badgedb-plugin/admin/partials that will handle pre-processing of the new sub-menu page.  use the pages that end in "proc.php" as examples.
5. Make a new function in badgedb-plugin/admin/class-badgedb-admin.php to do the pre-processing. This function should basically just include the script you created in step 4.
6. Go back to add_admin_menu() and under where you added your new menu page, call add_action() to let WordPress know this pre-processor should be called before displaying the page.  Look at the existing sub-menu page definitions there to see how it's done.

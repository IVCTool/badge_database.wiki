# Background

The plugin is based on an existing Github project:  [DevinVinson/WordPress-Plugin-Boilerplate](https://github.com/DevinVinson/WordPress-Plugin-Boilerplate)

This is an object-oriented PHP skeleton you can use to develop WordPress plugins.

# How the public interface is implemented

The public interface to the database makes use of the WordPress "short code" feature.  This means the public interface can be inserted into any page the site administrator wishes to use.  The style will follow from the site's theme.  

This public interface is greatly simplified from the original badge database.  The idea is to make it simple to see all the badges and get IVCT configuration files for them.  Most of the details that were explicitly shown to the public are now hidden.  There is no search functionality on the public interface at this time as the number of badges is very small and we can easily display them all at once.  If a search function becomes necessary in the future it can be added by modifying the public-facing code.

**NOTE:** it is no longer possible to edit the information in the database without having a WordPress account on the system.  The public interface is read-only!

## Where the shortcode is implemented

WordPress uses hooks to connect plugins to the core of WordPress.  The short code is registered with WordPress in the main plugin class:

`badgedb-plugin/includes/class-badgedb.php`

All public hooks (including the short code) are defined in:

`private function define_public_hooks() {`  
`     ...`  
`     $this->loader->add_shortcode( "badgedbpi", $plugin_public, "badgedb_public_entrypoint", $priority = 10, $accepted_args = 1 );`  
`}`  

The above code defines a short code called "badgedbpi" that accepts a single argument.  The function to process the short code is found in the `badgedb_public_entrypoint` function of the public class for the plugin.  In this plugin the public class is found here:

`badgedb-plugin/public/class-badgedb-public.php`

This function deals with the attributes in the short code and then assembles the HTML / PHP code that will appear in the short code's place.  If the short code is used correctly the code found in this location will create the display (errors will prevent this file from being included):

`badgedb-plugin/public/partials/badgedb-public-display.php`




This version of the Badge Database is no longer maintained and this information is obsolete.
# Platform
The system was designed to run on a simple LAMP stack (Linux, Apache, MySQL, PHP) and was originally implemented on a VMWare virtual machine downloaded from TurnKeyLinux.org.

The current version of the database comes in the form of a WordPress Plugin.  Please see the plugin documentation for information about compatibility with WordPress.

## Software Versions
The versions of Linux and Apache Web Server are not important, as long as they can run with the required versions of PHP and MySQL.

The current code is written for:
PHP Version     7.0.0
MySQL Version   5.5.44

The code may work on other versions, but those configurations are unsupported.  The database calls use the mysqli API and will not work on older versions of PHP that do not include this API.
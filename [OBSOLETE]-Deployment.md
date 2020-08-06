This version of the Badge Database is no longer maintained and this information is obsolete.

# Deployment
Deployment requires that a MySQL database and web server are set up and available (see [the platform documentation for versions](https://github.com/MSG134/badge_database/wiki/Capability-Badge-Database-Platform) ).

## PHP

In the repository, you will find a directory called "src". This is the PHP code that must be placed in the file system of your web server to be accessible ( on Linux this is typically /var/www).  

## SQL
There is also a folder called "sql" that contains a single file; the SQL statements required to build and populate the database.  This SQL file is text and you should be able to execute it within the MySQL environment you've set up (at the command line or using whatever MySQL management tool is available on your server).

## Database users and connection to PHP
To make your installation secure you should create a MySQL user with permission to read and write the badgesdb database.  Once you have done that you will need to edit the connection PHP script (src\Connections\badgesdbcon.php) so that the username and password you created match what's in the file.

If you are not running the MySQL server on the same machine as the web server you will also need to change the value of the $hostname_badgesdbcon variable to match the location of the database server.

## Special directories
Three direcctories require special permissions: atcs_files, badge_graphics, and backup.  These directories are written to by the scripts.  The purposes of them are:
* **atcs_files** holds the documents that actually explain what the test is meant to accomplish and how.  These could be large so they are not stored directly in the database.
* **badge_graphics** holds the graphics associated with dabase recrods.  These are not stored in the database for exactly the same reason as above.
* **backup** when an editor does a database backup the files are written here for retrieval.

You must setup your file permissions on these directories so that the PHP scripts can both read and write to them.  How you do that will vary from system-to-system.  Consult your web server and OS documentation.

You can change the names of these directories, but if you do it is important to update the globals.php script.  This script is included by various scripts and defines the location of these directories.
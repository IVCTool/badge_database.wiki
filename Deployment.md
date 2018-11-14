# Deployment
Deployment requires that a MySQL database and web server are set up and available (see [the platform documentation for versions](https://github.com/MSG134/badge_database/wiki/Capability-Badge-Database-Platform) ).

In the repository, you will find a directory called "src". This is the PHP code that must be placed in the file system of your web server to be accessible ( on Linux this is typically /var/www).  There is also a folder called "sql" that contains a single file; the SQL statements required to build and populate the database.  This SQL file is text and you should be able to execute it within the MySQL environment you've set up (at the command line or using whatever MySQL management tool is available on your server).


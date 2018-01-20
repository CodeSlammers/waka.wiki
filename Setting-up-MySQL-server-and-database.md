Most of the times, you'll need to integrate a database with your server. There are many different servers available, but we're going to use MySQL. Here are what you'll need to install:

* MySQL server
* MySQL Workbench (to configure MySQL databases as well as to run SQL queries directly)

After you install the above software, you'll need to create a database for your server. Open MySQL Workbench, select the server, and run the following command:

    CREATE DATABASE my_database

This will create a database named `my_database`. (You'll need to reload the "SCHEMAS" section on the left pane of MySQL Workbench to see this database.

Now, you can integrate this database in your project. To do so, modify the `SQLALCHEMY_DATABASE_URI` variable in `/config/dev.config.py` file. 
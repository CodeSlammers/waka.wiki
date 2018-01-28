Most of the times, you'll need to integrate a database with your server. There are many different servers available, but we're going to use MySQL. Here are what you'll need to install:

* XAMPP for PHP 7.* (not the VM version).

After you install the above software, you'll need to run Apache as well as MySQL. Launch XAMPP, and click "Start"  for "Apache" and MySQL (or MariaDB). 

Then go to `http://localhost/phpmyadmin`. (If the URL doesn't work, try `http://localhost:5000/phpmyadmin` This is your MySQL interface.

Now, add a database for this project, say, named `my_database`. You can integrate this database in your project. by modify the `SQLALCHEMY_DATABASE_URI` variable in `/config/dev_config.py` file. 
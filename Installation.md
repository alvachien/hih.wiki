# Overview
To install HIH, you need a HTTP/HTTPS server with database installed. Your HTTP/HTTPS service need PHP enabled. It's also possible to have two severs for HTTP and database installed separately.

***

The recommendation here is, Apache HTTP server (or IIS), PHP and MySql (or MariaDB); 

***

# Detail installation steps
* Step 1. Create a database on the database server;
* Step 2. Run the SQL script -DBPrepation.sql- under Sqls folder. Due to the fact that the SQL script write for MySql/MariaDB, some modifications are required for other database.
* Step 3. Setup the www folder, and copy the files;
* Step 4. Change the config.php under scripts folder;

> // 1. MySql part

> // 1.1 Database connection part -- need change when setup the website

> define('MySqlHost', 'localhost', false);

> define('MySqlUser', 'user', false);

> define('MySqlPwd', 'password', false);

> define('MySqlDB', 'hihdatabase', false);
    
* Step 5. Use the browser to launch the index.html;

# Congs! Now you can enjoy the journey of using HIH.
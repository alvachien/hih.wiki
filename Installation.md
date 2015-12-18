# Overview
To install HIH, you need a HTTP/HTTPS server with database installed. Your HTTP/HTTPS service need PHP enabled. It's also possible to have two severs for HTTP and database installed separately.

***

The recommendation here is, Apache HTTP server (or IIS), PHP and MySql (or MariaDB); 

***

# Detail installation steps
* Step 1. Create a database on your own database server, for instance, create a new database named 'myhih';
* Step 2. Run the SQL script -**DBFull.sql**- under Sqls folder on your new created database. Due to the fact that the SQL script was written for MySql/MariaDB, some modifications are required for other database providers.
* Step 3. Create a new sub folder on root folder of the HTTP server, let say, you create a sub folder named 'myhih', and copy all the files to that folder;
* Step 4. Change the config.php under scripts folder;

> // 1. MySql part

> // 1.1 Database connection part -- need change when setup the website

> define('MySqlHost', 'localhost', false); // You own DB host address!!!

> define('MySqlUser', 'user', false); // You own DB user!!!

> define('MySqlPwd', 'password', false); // You own DB password!!!

> define('MySqlDB', 'myhih', false);
    
* Step 5. Use the browser to launch the index.html; In the example demonstrated above, you can access 'localhost/myhih/index.html';

# Congs! Now you can enjoy the journey of using HIH;

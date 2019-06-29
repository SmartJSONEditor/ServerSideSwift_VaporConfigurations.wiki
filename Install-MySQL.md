# Install MySQL

## Install MySQL server

**Ubuntu Terminal**

`sudo apt-get update`

Install mysql-server

`sudo apt-get install mysql-server`

Allow Remote access

`sudo ufw allow mysql`

Start MySQL-Server

`sudo systemctl start mysql`

Launch at reboot support

`sudo systemctl enable mysql`

## Configure MySQL

Enter MySQL console

`sudo /usr/bin/mysql -u root -psudo`

> Password is nil, just press enter

> To exit the mysql shell mysql>quit

**MySQL Terminal**

## Update root password

mysql>`UPDATE mysql.user SET authentication_string = PASSWORD('{root user password}') WHERE User = 'root';`

mysql> `FLUSH PRIVILEGES;`

Print users

mysql> `SELECT User, Host, authentication_string FROM mysql.user;`

## Create databases

mysql> `CREATE DATABASE {database name};`

mysql> `SHOW DATABASES;`

## Add user to databases:

mysql> `INSERT INTO mysql.user (User,Host,authentication_string,ssl_cipher,x509_issuer,x509_subject)
VALUES('{username}','localhost',PASSWORD('{user password}'),'','','');`

mysql> `FLUSH PRIVILEGES;`

mysql> `SELECT User, Host, authentication_string FROM mysql.user;`

## Grant user database permissions

mysql> `GRANT ALL PRIVILEGES ON {database name}.* TO '{username}'@'localhost' identified by '{user password}';`

## Show user permissions
mysql> `SHOW GRANTS FOR '{username}'@'localhost';`


# Install MySQL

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

Enter MySQL console

`sudo /usr/bin/mysql -u root -psudo`

// Password is nil, just press enter

(To exit the mysql shell mysql>quit)




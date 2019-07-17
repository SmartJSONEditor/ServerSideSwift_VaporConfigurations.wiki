# Install Docker for MySQL local support

http://docker.com/docker-mac

Create user.

Download and install docker Mac App.

After Installing:

## Check for docker availability
**Terminal**

`docker ps`

## Create MySQL database
**Terminal**

`docker run --name {docker container name} -e MYSQL_ROOT_PASSWORD={root password} -e MYSQL_USER={username} -e MYSQL_PASSWORD={password} -e MYSQL_DATABASE={new database name} -p 3306:3306 -d mysql/mysql-server:5.6`

*Example*

`docker run --name mysql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_USER=jan -e MYSQL_PASSWORD=password -e MYSQL_DATABASE=vapor -p 3306:3306 -d mysql/mysql-server:5.6`

## Check for MySQL database

Enter as a root user to manage mysql via mysql console:

**Terminal**

`docker exec -it mysql mysql -u root -p{root password}`

`docker exec -it mysql mysql -u root -proot`

Show Databases

`mysql> SHOW DATABASES;`

To Quit mysql console

`mysql>quit`

## Restart Docker after macOS restart
**Terminal**

`docker start mysql`

## Check environment variables

````
docker exec {container name} env
```
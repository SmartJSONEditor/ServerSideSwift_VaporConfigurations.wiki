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

`docker run --name mysql -e MYSQL_USER={username} -e MYSQL_PASSWORD={password} -e MYSQL_DATABASE={database name} -p 3306:3306 -d mysql/mysql-server:5.6`

## Check for MySQL database
**Terminal**

`docker exec -it mysql mysql -u jan -ppassword`

## Restart Docker after machine restart
**Terminal**

`docker start mysql`

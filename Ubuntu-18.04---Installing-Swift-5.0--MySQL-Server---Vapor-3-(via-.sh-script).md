# Create a Ubuntu instance in AWS EC2
1. Login into your Amazon Web Services Console : **https://aws.amazon.com/console/**
2. Enter EC2 Manager: **https://console.aws.amazon.com/ec2/**
3. EC2 > Instances > **Launch Instance button**
4. Select **Ubuntu Server 18.04 LTS (HVM), SSD Volume Type - ami-026c8acd92718196b (64-bit x86) / ami-0c46f9f09e3a8c2b5 (64-bit Arm)**
[[https://github.com/SmartJSONEditor/ServerSideSwift_VaporConfigurations/blob/master/images/Ubuntu-instance-select.png]]
5. Select micro instance: **t2.micro (Variable ECUs, 1 vCPUs, 2.5 GHz, Intel Xeon Family, 1 GiB memory, EBS only)**
[[https://github.com/SmartJSONEditor/ServerSideSwift_VaporConfigurations/blob/master/images/Ubuntu-instance-type.png]]
6. Configure Instance Details: Default settings
7. Add Storage : Default settings
8. Add Tags: Default settings
9. Security Groups: 
[[https://github.com/SmartJSONEditor/ServerSideSwift_VaporConfigurations/blob/master/images/Ubuntu-security-groups.png]]
10. Lunch your instance and save your pem file key to disk.

# Configure FTP access
1. Get Public URL in form of http://**ec2-00-000-00-00.compute-1.amazonaws.com**
[[https://github.com/SmartJSONEditor/ServerSideSwift_VaporConfigurations/blob/master/images/Ubuntu-instance-list.png]]
2. Download CyberDuck or any other FTP client Cyberduck: **https://cyberduck.io/download/**
SFTP (SSH File Transfer Protocol)

### Establish new connection bookmark

* Connection type: **SFTP**
* Server: {Your Instance Public URL} example: **http://ec2-54-205-17-50.compute-1.amazonaws.com/**
* Port: **22**
* Username: **ubuntu**
* Password: {keep it empty}
* SSH Private Key: {select the EC2 generated .pem file, the same file you connect to ubuntu terminal via terminal ssh}
[[https://github.com/SmartJSONEditor/ServerSideSwift_VaporConfigurations/blob/master/images/Image%202019-06-29%20at%204.05.00%20PM.png]]

Connect to EC2 Instance via FTP client. 
Your home directory will be **/home/ubuntu/**

# Install Swift, MySQL , Vapor, Nginx via script
1. Create a new file on disk named: **install-swift-mysql-vapor.sh** with following script content:
```
echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
echo "Installing SWIFT 4.2.1"
echo ">>>>>>>>>>>>>>>>>>>>>>>>>"

wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | sudo apt-key add -
sudo apt-get update
sudo apt-add-repository "deb http://apt.llvm.org/bionic/ llvm-toolchain-bionic-6.0 main"
sudo apt-get install -y clang-6.0 lld-6.0
sudo apt-get install libcurl3 libpython2.7 libpython2.7-dev
wget https://swift.org/builds/swift-4.2.1-release/ubuntu1804/swift-4.2.1-RELEASE/swift-4.2.1-RELEASE-ubuntu18.04.tar.gz
tar xzf swift-4.2.1-RELEASE-ubuntu18.04.tar.gz
echo "export PATH=/usr/share/swift/usr/bin:$PATH" >> ~/.bashrc
source ~/.bashrc
swift --help
echo "SWIFT 4.2.1 Installed"

echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
echo "Installing CURL"
echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
sudo apt install curl
echo "CURL Installed"

echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
echo "Installing MySQL Server"
echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
sudo apt-get update
sudo apt-get install mysql-server
sudo ufw allow mysql
sudo systemctl start mysql
sudo systemctl enable mysql
echo "MySQL Server Installed"

echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
echo "Installing Vapor"
echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
curl -sL check.vapor.sh
curl -sL apt.vapor.sh -o apt.vapor.sh
bash ./apt.vapor.sh
sudo apt-get install vapor
vapor --help
echo "Vapor Installed"

echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
echo "Installing Nginx"
echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
sudo apt-get update
sudo apt-get install nginx
echo "Nginx Installed"

echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
echo "FINISHED INSTALLING SWIFT 4.2.1, MySQL Server, Vapor 3, Nginx"
echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
```

2. FTP upload this file into **/home/ubuntu/**
3. Open Mac terminal application, and cd into folder where your EC2 server instance .pem key is located in your mac.

`cd {somewhere your .pem file is located}`

4. Change access mod of the .pem file: 

`chmod 400 ec2-accesskey.pem`

3. Connect to your EC2 instance via Mac terminal 

`ssh -i "ec2-accesskey.pem" ubuntu@ec2-34-229-51-36.compute-1.amazonaws.com`

4. Change the permission for install file:

`sudo chmod +x install-swift-mysql-vapor.sh`

5. Run the install script

`./install-swift-mysql-vapor.sh`

> You will be asked to confirm installation, be prepared to respond several times with "y"

6. One you have confirmed all installation steps, 

````
>>>>>>>>>>>>>>>>>>>>>>>>>
FINISHED INSTALLING SWIFT 4.2.1, MySQL Server, Vapor 3
>>>>>>>>>>>>>>>>>>>>>>>>>
`````

# Review correct installation

In Ubuntu console check for swift, vapor and mysql
 
`swift --version`

> Swift version 4.2 (swift-4.2-RELEASE) Target: x86_64-unknown-linux-gnu

`vapor --version`

> Vapor Toolbox: 3.1.10

Enter MySQL console

`sudo /usr/bin/mysql -u root -psudo`

> mysql>

To exit mysql console just type: mysql>quit

`mysql>quit`

### Congratulations, you have installed Swift 4.2.1, MySQL server 5.7.26-0ubuntu0.18.04.1 & Vapor Toolbox: 3.1.10 & Nginx http server


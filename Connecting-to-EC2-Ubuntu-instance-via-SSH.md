# Connect to your server instance

EC2 has a connect button, inspect and use the terminal to connect

**Terminal**

`cd {somewhere where your .pem key was stored}`

Change the permission of .pem file to 400

`sudo chmod 400 ec2-accesskey.pem`

`ssh -i "ec2-accesskey.pem" ubuntu@ec2-54-90-89-9.compute-1.amazonaws.com`

`Welcome to Ubuntu 18.04.2 LTS (GNU/Linux 4.15.0-1039-aws x86_64)

...

...

ubuntu@ip-172-31-89-119:~$`


# Connect to your server instance

EC2 has a connect button, inspect and use the terminal to connect

**Terminal**

`cd {somewhere where your .pem key was stored}`

Change the permission of .pem file to 400

`sudo chmod 400 ec2-accesskey.pem`

`ssh -i "ec2-accesskey.pem" ubuntu@ec2-54-205-17-50.compute-1.amazonaws.com`

You will be connected as example:

`ubuntu@ip-172-31-89-119:~$`

> If you disable the instance, your ip, and DNS address will change, if you port custom domain into Ubuntu instance, you must actualize the A domain records and DN name servers.
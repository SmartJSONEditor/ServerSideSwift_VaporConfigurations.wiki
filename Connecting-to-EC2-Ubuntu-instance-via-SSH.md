# Connect to your server instance

EC2 has a connect button, inspect and use the terminal to connect

**Terminal**

`cd {somewhere where your .pem key was stored}`

Change the permission of .pem file to 400

`sudo chmod 400 ec2-accesskey.pem`

`ssh -i "ec2-accesskey.pem" ubuntu@ec2-54-90-89-9.compute-1.amazonaws.com`

`Welcome to Ubuntu 18.04.2 LTS (GNU/Linux 4.15.0-1039-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Sat Jun 29 01:27:34 UTC 2019

  System load:  0.0               Processes:           87
  Usage of /:   13.6% of 7.69GB   Users logged in:     0
  Memory usage: 14%               IP address for eth0: 172.31.89.119
  Swap usage:   0%

0 packages can be updated.
0 updates are security updates.



The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

ubuntu@ip-172-31-89-119:~$ 
`


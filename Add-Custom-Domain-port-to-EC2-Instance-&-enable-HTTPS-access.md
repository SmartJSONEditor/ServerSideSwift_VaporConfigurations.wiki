# Configure custom domain via Amazon Route 53

If you have custom domain via third party register, you will need to change the A Record IP address.

## Using Route 53 create A IPv4 Address record

1. Click on Hosted Zones
2. Click on selected domain
3. In EC2 console, get running instance IP Address: https://cl.ly/5b301717c88c
4. In EC2 console, get the DNS address of server: https://cl.ly/b0afec95b1e8
5. Route 53 click Create Record Set:
6. Select Type A IPv4 address
7. Input EC2 console instance IP Address into the value field. 54.90.89.9
8. Routing policy : Simple
9. Save

## Using Route 53 append EC2 server address into NS record
1. Edit NS - Name server field and append EC2 instance address such ec2-54-90-89-9.compute-1.amazonaws.com. (Note the .)
2. Save Record

## Install Certbot HTTPs access support

In order to append HTTPS access follow the instructions in:

https://certbot.eff.org/lets-encrypt/ubuntubionic-nginx

```
sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository universe
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
```

```
sudo apt-get install certbot python-certbot-nginx
```

```
sudo certbot --nginx
```


```
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Congratulations! You have successfully enabled https://swiftcloudcr.com

You should test your configuration at:
https://www.ssllabs.com/ssltest/analyze.html?d=swiftcloudcr.com
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/swiftcloudcr.com/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/swiftcloudcr.com/privkey.pem
   Your cert will expire on 2019-09-30. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot again
   with the "certonly" option. To non-interactively renew *all* of
   your certificates, run "certbot renew"
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le

```

If you need to append new domain name, just run 

```
sudo certbot certonly
```

And append new domain name
```
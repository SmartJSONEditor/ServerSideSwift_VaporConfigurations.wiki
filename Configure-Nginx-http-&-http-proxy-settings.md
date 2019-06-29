# Setup HTTP proxy file

In order to listen on default http port: 80, we need to configure a server "redirect" to our vapor app running on 8080 to port to regular http access.

Using Cyberduck FTP client, ftp into **/etc/nginx/sites-enabled/**

Save the following code as proxy file, and upload it to home folder /home/ubuntu/

```
server {
    server_name vaporaccountsbase.com;
    listen 80;

    root /home/ubuntu/vaporaccountsbase/Public/;

    location @proxy {
        proxy_pass http://127.0.0.1:8080;
        proxy_pass_header Server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass_header Server;
        proxy_connect_timeout 3s;
        proxy_read_timeout 10s;
    }
}
```

Move the file into /etc/nginx/sites-enabled/

`sudo mv proxy /etc/nginx/sites-enabled/`

Restart Nginx


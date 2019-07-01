# Setup HTTP proxy file

In order to listen on default http port: 80, we need to configure a server "redirect" to our vapor app running on 8080 to port to regular http access.

Using Cyberduck FTP client, ftp into **/etc/nginx/sites-enabled/**

Backup/copy the **default** file, to disk just in case.

Save the following code as proxy file (default) default as name no extension and upload it to home folder **/home/ubuntu/** via FTP.

```
server {
        listen 80 default_server;
        listen [::]:80 default_server;
	root /var/www/html;
	index index.html index.htm index.nginx-debian.html;
	server_name _;
        try_files $uri @proxy;
        location @proxy {
                proxy_pass http://127.0.0.1:8080;
                proxy_pass_header Server;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_pass_header Server;
                proxy_connect_timeout 3s;
                proxy_read_timeout 10s;
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                #try_files $uri $uri/ =404;
        }
}
```

Move the file into **/etc/nginx/sites-enabled/**

`sudo mv proxy /etc/nginx/sites-enabled/`

Restart Nginx

`sudo service nginx restart`

Now run your vapor app

**Ubuntu Terminal**

`cd {project folder}`

`vapor run`

Application will run on default 8080 port.

Now you can access the URL without specifying the port such:

http://ec2-54-90-89-9.compute-1.amazonaws.com/


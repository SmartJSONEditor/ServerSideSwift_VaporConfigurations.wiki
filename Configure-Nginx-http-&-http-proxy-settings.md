# Setup HTTP proxy file

In order to listen on default http port: 80, we need to configure a server "redirect" to our vapor app running on 8080 to port to regular http access.

Using Cyberduck FTP client, ftp into **/etc/nginx/sites-enabled/**
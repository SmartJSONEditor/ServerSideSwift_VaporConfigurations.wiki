# Create shell script file for more automated 

Your FTP client will have full write/read/update access into **/home/ubuntu** directory.

1. Create a new subdirectory scripts at **/home/ubuntu/scripts**
2. Create a new file with name: **update-nginx-server-config.sh** inside scripts directory with content:

```
echo "Starting script"
sudo cp payloadfiles/nginx/default /etc/nginx/sites-enabled/
sudo service nginx restart
echo "Script Ended"
```
3. Save file and create subdirectory **payloadfiles**, and add **nginx** directory **default** (Configuration file of nginx server) **/home/ubuntu/scripts/payloadfiles/nginx/default**

4. Modify the default file content via FTP(FTP Edit file) and re-upload it upon save.

5. Change mod of the shell script 

```
sudo chmod +x update-nginx-server-config.sh
```

6. Call the script as executable
```
./update-nginx-server-config.sh
```





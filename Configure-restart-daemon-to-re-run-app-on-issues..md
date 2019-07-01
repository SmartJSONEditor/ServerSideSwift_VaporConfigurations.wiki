# Restart deamon configuration

When application has issue or crashes, the restart daemon will re run the app. This step will assure our vapor app have always running.

create a new file named: {projectname or foldername}.service on your local disk with following template:

file: **vaporappservice_debug.service**

```
# Systemd service file for a Vapor app
# put in /lib/systemd/system
# use: systemctl clean stop/start/reload/restart/status app.service
#
# put config files in /lib/systemd/system/app.service.d/myenv.conf

[Unit]
Description={Some description}
After=syslog.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/{vapor app folder name}
ExecStart=/home/ubuntu/{vapor app folder name}/.build/debug/Run --hostname 0.0.0.0 --port 9000
Restart=on-abort

[Install]
WantedBy=multi-user.target

```
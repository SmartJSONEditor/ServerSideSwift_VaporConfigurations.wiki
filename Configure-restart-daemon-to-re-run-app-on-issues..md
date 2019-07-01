# Restart deamon configuration

When application has issue or crashes, the restart daemon will re run the app. This step will assure our vapor app have always running.

create a new file named: {projectname or foldername}.service on your local disk with following template:

file: **vaporaccountsbase-debug.service**

```
# Systemd service file for a Vapor app
# put in /lib/systemd/system
# use: systemctl clean stop/start/reload/restart/status {filename}.service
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

file: **vaporaccountsbase-release.service**

```
# Systemd service file for a Vapor app
# put in /lib/systemd/system
# use: systemctl clean stop/start/reload/restart/status {filename}.service
#
# put config files in /lib/systemd/system/app.service.d/myenv.conf

[Unit]
Description={Some description}
After=syslog.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/{vapor app folder name}
ExecStart=/home/ubuntu/{vapor app folder name}/.build/release/Run --hostname 0.0.0.0 --port 8080
Restart=on-abort

[Install]
WantedBy=multi-user.target

```

Upload both dev, release files into **/home/ubuntu/**

Move the files into **/lib/systemd/system**

`sudo mv vaporaccountsbase-debug.service /lib/systemd/system`

`sudo mv vaporaccountsbase-release.service /lib/systemd/system`

Change mod

`sudo chown root:root /lib/systemd/system/vaporaccountsbase-debug.service`

`sudo chown root:root /lib/systemd/system/vaporaccountsbase-release.service`

## Build development & production releases of vapor app

Now build development and release versions of vapor app.

CD into {vapor app project folder}

`vapor build`

`vapor build --release`

## Run daemon services

Reload system deamon services: 

`sudo systemctl daemon-reload`

Check for running applications:

`systemctl status vaporaccountsbase-debug`


If you need to review status of running deamon apps:  use sudo systemctl clean stop/start/reload/restart/status {app file name, as uploaded into lib/systemd/system}

`sudo systemctl start vaporaccountsbase-debug`

`sudo systemctl start vaporaccountsbase-release`

Command + c to exit






 
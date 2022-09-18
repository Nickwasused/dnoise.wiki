# Info
For this Guide, I assume that Pi-Hole is already installed and working!  

Other assumptions for this Guide:  
- the default User is pi
- you are on a Debian based distro e.g. Raspbian, diet-pi

# Install

At first, make sure that your system is up-to-date!  
`sudo apt update && sudo apt upgrade -y`  
If `git` is not installed, then install it: `sudo apt install git -y`  
If `python3-venv` is not installed, then install it: `sudo apt install python3-venv -y`

- Start by cloning the repo: `git clone git@github.com:Nickwasused/dnoise.git`  
- Get into the cloned repo: `cd dnoise`
- Create a new virtual environment: `python3 -m venv .`
- Use the created virtual environment: `source bin/activate`
- Install the script dependencies: `pip3 install -r requirements.txt`

Now we need to edit the config file:
- `cp config.example.json config.json`
- Fill in the value `auth`. You can get the `WEBPASSWORD` from here `sudo cat /etc/pihole/setupVars.conf`
- `nano config.json`

See https://github.com/Nickwasused/dnoise/wiki/Config-File for further information.

Now you should be able to run the script: `python3 dnoise.py`

# Auto-Start

Let's add a systemd service, as we don't want to keep a shell open or some other weird stuff.

- Create a new systemd file: `sudo nano /etc/systemd/system/dnoise.service`
Add the following content:
```
[Unit]
Description=dnoise service
After=network.target
StartLimitIntervalSec=0

[Service]
SyslogIdentifier=noise
Type=simple
User=pi
Restart=on-failure
RestartSec=60
ExecStart=/home/pi/dnoise/bin/python3 /home/pi/dnoise/dnoise.py
WorkingDirectory=/home/pi/dnoise
Environment=PYTHONUNBUFFERED=1
PrivateTmp=true
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=false
ReadOnlyDirectories=/
ReadWriteDirectories=/home/pi/dnoise/

[Install]
WantedBy=multi-user.target
```

- Now enable the service on boot: `sudo systemctl enable dnoise`
- And finally start the service: `sudo service dnoise start`

# Automatic restart

The script will download a new list of Domains every 7 days but for that you need to re-run the script, we let crontab do that for us: `sudo crontab -e`  
Now add the following line at the bottom:  
`@weekly systemctl restart dnoise`


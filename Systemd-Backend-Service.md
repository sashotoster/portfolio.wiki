## RVM alias and gemset:
```
rvm gemset create backend
rvm alias create backend 2.5.1@backend
rvm default backend
echo $rvm_path/wrappers/backend # To get paths
```
## Service management
```
sudo touch /etc/systemd/system/backend.service
sudo nano /etc/systemd/system/backend.service
sudo systemctl enable backend.service
sudo systemctl daemon-reload
```
## Service config
```

[Unit]
Description=Portfolio Backend Service
After=network.target

[Service]
Type=simple
User=webmaster
WorkingDirectory=/home/webmaster/portfolio/current
#ExecStart=/home/webmaster/.rvm/wrappers/backend/bundle exec puma
ExecStart=/home/webmaster/.rvm/rubies/ruby-2.5.1/bin/ruby bin/server
Restart=always
RestartSec=10
KillMode=mixed
SyslogIdentifier=backend
TimeoutSec=30
#Environment=ONE='one' "TWO='two two' too" THREE=
#EnvironmentFile=/path/to/file/with/variables

[Install]
WantedBy=multi-user.target
```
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
ExecStart=/home/webmaster/.rvm/wrappers/backend/bundle exec ruby server.rb
Restart=always
RestartSec=10
KillMode=mixed
SyslogIdentifier=backend
PIDFile=/home/webmaster/portfolio/shared/pids/portfolio.pid

[Install]
WantedBy=multi-user.target
```
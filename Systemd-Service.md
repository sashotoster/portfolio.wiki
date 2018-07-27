`rvm alias create portfolio ruby-2.5.1@default`

`sudo touch /etc/systemd/system/portfolio.service`

`sudo nano /etc/systemd/system/portfolio.service`

```
[Unit]
Description=Portfolio Backend Service
After=network.target

[Service]
Type=simple
User=webmaster
WorkingDirectory=/home/webmaster/portfolio/current
ExecStart=/home/nanodano/my_daemon --option=123
Restart=always
```
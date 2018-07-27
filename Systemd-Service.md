`rvm thing`
`sudo touch`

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
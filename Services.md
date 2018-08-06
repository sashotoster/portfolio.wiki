## Service init
```
sudo systemctl enable backend.service
sudo systemctl daemon-reload
```
## Enable nginx website
```
sudo rm /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/alexandra /etc/nginx/sites-enabled/alexandra
```
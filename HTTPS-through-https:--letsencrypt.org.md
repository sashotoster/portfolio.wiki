```
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
sudo certbot --nginx -d alexandra.rys.me -d www.rys.me -d rys.me
```
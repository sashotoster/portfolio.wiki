## General
```
sudo nano /etc/nginx/nginx.conf
    # server_names_hash_bucket_size 64;
sudo rm /etc/nginx/sites-enabled/default
sudo nano /etc/nginx/sites-available/alexandra
sudo ln -s /etc/nginx/sites-available/alexandra /etc/nginx/sites-enabled/alexandra
```
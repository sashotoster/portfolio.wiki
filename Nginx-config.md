```
sudo nano /etc/nginx/nginx.conf
    # server_names_hash_bucket_size 64;
    client_max_body_size 100m;
sudo rm /etc/nginx/sites-enabled/default
sudo nano /etc/nginx/sites-available/alexandra
sudo ln -s /etc/nginx/sites-available/alexandra /etc/nginx/sites-enabled/alexandra
```
```
server {
  server_name alexandra.rys.me;

  root /home/webmaster/portfolio/current/client/build/;
  index index.html;

  location /api {
    proxy_pass http://unix:/home/webmaster/portfolio/current/tmp/puma.sock;
  }

  error_page 404 = @not_found;
  location @not_found {
    rewrite  .*  / permanent;
  }
}

```
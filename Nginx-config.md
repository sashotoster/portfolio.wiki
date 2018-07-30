## General
```
sudo nano /etc/nginx/nginx.conf
    # server_names_hash_bucket_size 64;
    client_max_body_size 100m;
sudo rm /etc/nginx/sites-enabled/default
sudo nano /etc/nginx/sites-available/alexandra
sudo ln -s /etc/nginx/sites-available/alexandra /etc/nginx/sites-enabled/alexandra
```
## Server block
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
    return 302 /;
  }
}

server {
    server_name rys.me;
    return 302 $scheme://alexandra.rys.me$request_uri;
}
```
## GZIP
```
        #gzip on;
        gzip_vary on;
        gzip_min_length 1024;
        gzip_comp_level 9;
        gzip_proxied expired no-cache no-store private auth;
        gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml;
```
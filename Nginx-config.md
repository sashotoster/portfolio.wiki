```
sudo nano /etc/nginx/nginx.conf
    # server_names_hash_bucket_size 64;
sudo rm /etc/nginx/sites-enabled/default
sudo nano /etc/nginx/sites-available/alexandra
sudo ln -s /etc/nginx/sites-available/alexandra /etc/nginx/sites-enabled/alexandra
```

```
server {
   listen 80 default_server;
   root /var/www/[Your repo name]/build;
   server_name [your.domain.com] [your other domain if you want to];
   index index.html index.htm;
   location / {
   }
}
location /files/ { 
   autoindex on;
   root /var/www/[your repo name]/files;
}
```
```
upstream app {
    # Path to Puma SOCK file, as defined previously
    server unix:/home/deploy/appname/shared/sockets/puma.sock fail_timeout=0;
}

server {
    listen 80;
    server_name localhost;

    root /home/deploy/appname/public;

    try_files $uri/index.html $uri @app;

    location @app {
        proxy_pass http://app;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;
    }

    error_page 500 502 503 504 /500.html;
    client_max_body_size 4G;
    keepalive_timeout 10;
}
```
```
server {
    listen       ...;
    ...
    location / {
        proxy_pass http://127.0.0.1:8181;
    }
    
    location /api {
        proxy_pass http://127.0.0.1:8080;
    }
}
```

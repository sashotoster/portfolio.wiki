## General
```
sudo nano /etc/nginx/nginx.conf
    # server_names_hash_bucket_size 64;
sudo rm /etc/nginx/sites-enabled/default
sudo nano /etc/nginx/sites-available/alexandra
sudo ln -s /etc/nginx/sites-available/alexandra /etc/nginx/sites-enabled/alexandra
```
## Server block
```
server {
    server_name rys.me;
    return 302 $scheme://alexandra.rys.me$request_uri;
}

server {
  server_name alexandra.rys.me;
  root /home/webmaster/portfolio/current/client/build/;
  index index.html;

  location ~* .(jpg|jpeg|png|gif|ico|css|js)$ {
    expires 365d;
  }

  location /api {
    proxy_pass http://unix:/home/webmaster/portfolio/current/tmp/puma.sock;
  }
  error_page 404 = @not_found;
  location @not_found {
    return 302 /;
  }
}
```
## Optimizations
```
        gzip on;
        gzip_min_length 1024;
        gzip_comp_level 2;
        gzip_proxied expired no-cache no-store private auth;
        gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml;

        client_body_buffer_size 10K;
        client_header_buffer_size 1k;
        client_max_body_size 8m;
        large_client_header_buffers 2 1k;
        client_body_timeout 12;
        client_header_timeout 12;
        keepalive_timeout 15;
        send_timeout 10;

        access_log off;
        error_log off;
```
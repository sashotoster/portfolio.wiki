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

  location ~* .(svg|jpg|jpeg|png|gif|ico|css|js)$ {
    access_log off;
    log_not_found off;
    expires max;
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
        user webmaster;

        gzip_static on;
        gzip on;
        gzip_disable "msie6";
        gzip_http_version 1.1;
        gzip_vary on;
        gzip_proxied any;
        gzip_buffers 32 8k;
        gzip_min_length 256;
        gzip_comp_level 9;
        gzip_types text/html text/plain application/json text/css text/xml text/javascript application/javascript application/xml application/vnd.ms-fontobject application/x-font-ttf font/opentype image/svg+xml image/x-icon;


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
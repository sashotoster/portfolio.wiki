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
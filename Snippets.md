### Deployment
Add ssh agent ~/.zshrc first
```
bundle exec cap deploy
```

### Webserver management:
```
sudo systemctl stop nginx
sudo systemctl start nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
```
Frontend build
```
npm install
npm run-script build
```


### Memory leak
```
sudo systemctl restart systemd-journald
```
### SSH agent
```
eval `ssh-agent`
ssh-add ~/.ssh/id_rsa
```

### Webserver management:
```
sudo systemctl stop nginx
sudo systemctl start nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
```
### Memory leak
```
sudo systemctl restart systemd-journald
```
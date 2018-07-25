### Node management
Add ssh agent ~/.zshrc first
```
ssh webmaster@rys.me
bundle exec cap deploy
```
* Webserver management: `sudo systemctl <command> <service>`
* services: `nginx`
* commands: `start/stop/restart/reload`


Build and startup
```
npm install
npm run-script build # start
ruby server.rb
```

### Memory leak provisionary
```
sudo nano /etc/systemd/journald.conf # Storage=none
sudo systemctl restart systemd-journald
```
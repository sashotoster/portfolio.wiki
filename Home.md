### Node management
Add ssh agent ~/.zshrc first
```
ssh webmaster@rys.me
bundle exec cap deploy
bundle exec puma
```
* Webserver management: `sudo systemctl <command> <service>`
* services: `nginx`, `backend`
* commands: `start/stop/restart/reload`


Build and startup
```
bundle exec ruby server.rb
bundle exec pry -I . -r server.rb

npm install
npm run-script build # start
```

### Memory leak provisionary
```
sudo nano /etc/systemd/journald.conf # Storage=none
sudo systemctl restart systemd-journald
# Currently enabled
```
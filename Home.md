### Node management
Add ssh agent ~/.zshrc first
```
ssh webmaster@rys.me
bundle exec cap deploy
```
* Webserver management: `sudo systemctl <command> <service>`
* services: `nginx`, `backend`
* commands: `start/stop/restart/reload`

Build and startup
```
npm install
npm run-script build
bundle install
```
```
bundle exec pry -I . -r server.rb # Console
bundle exec puma                  # Backend
npm run-script start              # Frontend
```

### Memory leak provisionary
```
sudo nano /etc/systemd/journald.conf # Storage=none
sudo systemctl restart systemd-journald
# Currently enabled
```
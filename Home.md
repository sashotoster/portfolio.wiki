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
npm run-script build
ruby server.rb
```

### Memory leak
```
sudo systemctl restart systemd-journald
```
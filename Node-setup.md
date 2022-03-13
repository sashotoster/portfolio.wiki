### Generic setup - root
```
hostname rys-1
nano /etc/hostname
nano /etc/hosts
apt update
apt upgrade
adduser webmaster
usermod -aG sudo webmaster
sudo cp .ssh/authorized_keys /home/webmaster/.ssh
chown -R webmaster:webmaster /home/webmaster/.ssh
sudo nano /etc/ssh/sshd_config
	PermitRootLogin yes
	PasswordAuthentication no
sudo visudo 
	webmaster ALL=(ALL) NOPASSWD:ALL
```
### User setup & security
```
ssh-keyscan github.com >> ~/.ssh/known_hosts
loginctl enable-linger webmaster
nano ~/.bashrc # ~/.zshrc
	# In the beginning:
	export PORTFOLIO_ENV="production"
        export EDITOR="nano"
```
### Firewall
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 'Nginx Full'
sudo ufw enable
sudo ufw start

# Amazon outline
sudo ufw allow 1024:65535/tcp
sudo ufw allow 1024:65535/udp
```
### Digital Ocean console access
```
wget -qO- https://repos-droplet.digitalocean.com/install.sh | sudo bash
```

### AWS Outline server
```
sudo bash -c "$(wget -qO- https://raw.githubusercontent.com/Jigsaw-Code/outline-server/master/src/server_manager/install_scripts/install_server.sh)"
```

### RVM & Ruby
```
sudo apt install gnupg2
gpg2 --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable --ruby
rvm rvmrc warning ignore allGemfiles
# To update ruby:
gpg2 --keyserver hkp://pool.sks-keyservers.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
rvm get stable
rvm install 2.5.5
rvm --default use 2.5.5
```
### Node
```
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo npm cache clean -f
sudo npm install -g n
sudo n stable           # node 10.8 
sudo npm install -g npm # npm 6.3
```
### Other dependencies
```
sudo apt install nginx
sudo apt install git
sudo apt install zopfli
sudo apt autoremove
gem install bundler
```
### Linked files creation
```
touch ~/portfolio/shared/.env
nano ~/portfolio/shared/.env
  # RACK_ENV=development
touch ~/portfolio/shared/client/.env
nano ~/portfolio/shared/client/.env
  # NODE_ENV=development
bundle exec cap deploy:infra
```
## Papertrail
```
wget "https://github.com/papertrail/remote_syslog2/releases/download/v0.20/remote-syslog2_0.20_amd64.deb"
sudo dpkg -i remote-syslog2_0.20_amd64.deb
sudo systemctl enable remote_syslog
```
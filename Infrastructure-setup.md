## Generic setup
* hostname rys-1
* nano /etc/hostname
* nano /etc/hosts
* apt update
* apt upgrade

## Regular user
* adduser webmaster
* usermod -aG sudo webmaster
* sudo cp .ssh/authorized_keys /home/webmaster/.ssh
* chown webmaster:webmaster /home/webmaster/.ssh/authorized_keys
* sudo nano /etc/ssh/sshd_config
	* PermitRootLogin yes
	* PasswordAuthentication no
* sudo visudo 
	* webmaster ALL=(ALL) NOPASSWD:ALL

## Firewall & webserver
* sudo apt install nginx
* sudo ufw allow 'Nginx Full'
* sudo ufw default deny incoming
* sudo ufw default allow outgoing
* sudo ufw allow ssh
* sudo ufw enable
* sudo ufw start

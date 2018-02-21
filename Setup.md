# Setup
## Setting up SSH keys
* To create ssh keys on ubuntu follow https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2
## Create droplet
* Copy the contents of .ssh/id_rsa.pub into the ssh-key dialog
* Finish creating the droplet
* You can test that it works by copying the IP-address to the virtual server and ssh-ing into it with
`ssh root@server_ip`
## Add a user with sudo access
* To add a user follow https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart
## Simplify ssh access from your client
* Add our public ssh key to our newly created user
```
mkdir /home/username/.ssh
sudo cp /root/.ssh/authorized_keys /home/username/.ssh
sudo chown username /home/username/.ssh/authorized_keys
```
* We can now do `ssh username@server_ip`
* To simplify this even more, add the following lines to ~/.ssh/config on your **client machine**
```
Host mydroplet
        HostName ip_address
        User username
```
* You can now access the server with `ssh mydroplet`
## Install nginx ([from this guide](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-16-04))
* Now would be a good time to upgrade our packages
```
sudo apt update
sudo apt upgrade
```
* Then let's install nginx
```
sudo apt install nginx
```
* If it installed successfully the server should already have been started. We can check it with systemd like so
```
systemctl status nginx
```
This should produce the following output
```
● nginx.service - A high performance web server and a reverse proxy server
   Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
   Active: active (running) since Wed 2018-02-21 12:51:23 UTC; 8min ago
 Main PID: 23687 (nginx)
   CGroup: /system.slice/nginx.service
           ├─23687 nginx: master process /usr/sbin/nginx -g daemon on; master_process on
           └─23688 nginx: worker process 
```
We can also nagivate to server_ip in our browser and see the nginx welcome page
* Your droplet is now serving the contents of /var/www/html

## Install MySQL
* Begin by installing mysql-server
```
sudo apt-get install mysql-server
```
The installer will ask you to set a root password. Set a strong one and write it down somewhere safe. It will usually just be read from a config file somewhere anyway.
* Secure the installation
```
mysql_secure_installation
```
The process will ask you a lot of difficult questions.
* We're going with the following configuration
  - Validate Passwords?: **No**
  - Change password?: **No**
  - Remove anonymous users?: **Yes**
  - Disallow root login remotely?: **Yes**
  - Remove test database?: **No**
  - Reload privilege tables?: **Yes**
## Install PHP
* Install php process manager for nginx
```
sudo apt-get install php-fpm php-mysql
```
* Open the configuration file (you can check your php version with `php --version`
```
sudo nano /etc/php/7.0/fpm/php.ini
```
* Find the line `;cgi.fix_pathinfo=1`, uncomment it and set it to 0. It should then look like
```
cgi.fix_pathinfo=0
```
Note, it is extremely insecure to set this to 1 and is not reccomended. 
* Save and close the file and restart php
```
sudo systemctl restart php7.0-fpm
```
## Configure nginx to use php-fpm
* Open the configuration file
```
sudo nano /etc/nginx/sites-available/default
```
* We will make the following changes to this file:
  - Add index.php in front of all the other index filenames (right in front of index.html)
  - Set server_name to server_ip (or domain name if DNS is setup)
  - Enable php by uncommenting the block starting with `location ~ \.php$ {` and with php7.0-fpm
  - Uncomment the .htacces block starting with `location ~ /\.ht {` too 

With all our changes the config file should look roughly like this (comments removed)
```
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /var/www/html;
    index index.php index.html index.htm index.nginx-debian.html;

    server_name server_domain_or_IP;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php7.0-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```
* Test the config file for syntax errors with 
```
sudo nginx -t
```
* Reload nginx with the new config if all went well
```
sudo systemctl reload nginx
```
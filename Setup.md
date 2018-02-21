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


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
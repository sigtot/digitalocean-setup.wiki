# Setup
## Setting up SSH keys
* To create ssh keys on ubuntu follow https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2
## Create droplet
* Copy the contents of .ssh/id_rsa.pub into the ssh-key dialog
* Finish creating the droplet
* You can test that it works by copying the IP-adress to the virtual server and ssh-ing into it with
`ssh root@ip`
## Add a user with sudo access
* To add a user follow https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart

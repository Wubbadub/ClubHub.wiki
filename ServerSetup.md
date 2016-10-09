# Server Setup
To start from scratch

* First spin up a server and add 
* `root@138.68.47.4` to log into the system (ensure your public ssh key has been added)
* `adduser wubbadub` to create a user to become sudo/admin
* `adduser clubhub` to create the clubhub service user
* `gpasswd -a wubbadub sudo` to add wubbadub to the sudo group
* `curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.0/install.sh | bash` to install nvm
* `sudo ln -s `which nodejs` /usr/bin/node`
* `nvm install 6.7` installs version 6.7 of node

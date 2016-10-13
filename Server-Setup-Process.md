To start from scratch

1. First spin up a server and add `root@138.68.47.4` to log into the system (ensure your public ssh key has been added)
1. `adduser wubbadub` to create a user to become sudo/admin
1. `adduser clubhub` to create the clubhub service user
1. `gpasswd -a wubbadub sudo` to add wubbadub to the sudo group
1. `curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.0/install.sh | bash` to install nvm
1. `sudo ln -s `which nodejs` /usr/bin/node`
1. `nvm install 6.7` installs version 6.7 of node

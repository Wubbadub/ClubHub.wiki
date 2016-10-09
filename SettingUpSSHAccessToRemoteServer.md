# Connecting to Server

####Goal
* log in to remote server via ssh as someUser e.g. `ssh someUser@<server-ip-address-or-hostname>`

####Requirements
* Your __public__ ssh key (i.e. contents of `id_rsa.pub` file) must be appended to `/home/someUser/.ssh/authorized_keys` on the server
    * Someone with access to the server must help you with this part
    * Your public ssh key is typically found in `~/.ssh/` on your local machine.
        * to create a public key if necessary, run `ssh-keygen -t rsa -b 4096 -C "your-email-address-for-ID-purposes"` in `~/.ssh/` on your local machine.

####Optional
* For convenience: add the following to `~/.ssh/config` on your local machine (create this file if absent):
            Host <memorable-abbreviation-of-server>
                Hostname <server-ip-address>
                User someUser
    * Notably, more fields may be initialized (`Port`, for example), but this should suffice for basic ssh access.
* After doing the above: `ssh <memorable-abbreviation-of-server>` is equivalent to `ssh someUser@<server-ip-address-or-hostname>`


### Gain Access -- in detail

* Open terminal
* Setup .ssh folder
	* `cd ~` to navigate to the user's home directory
	* `cd .ssh` to navigate into the ssh directory
		* `mkdir .ssh` to create it if it doesn't exist
	* `ls` to see if config file is there
		* `touch config` to create it
* Create new or use existing ssh keys
	* `ls` to see what keys are there
	* Create new key (if necessary)
		* `ssh-keygen -t rsa -b 4096 -C "your-label-here"` to create a new ssh rsa private/public key pair with a label in the public key (to help later identify)
			* _upon key name prompt_, either leave it blank to create a key called `id_rsa` in the `.ssh` folder, or include the folder location (e.g. `home/user/.ssh/keyName`) along with the key name, to ensure it ends up in the `.ssh` folder. 
			* _upon password prompt_, the field may be left blank - this is the password you will enter when using the ssh key (say to connect), but as long as the private key does not end up on foreign systems, it should not be an issue
		* `ssh-add ~/.ssh/keyName` where keyName is `id_rsa` or your custom key name, to add the private key to your ssh-agent
* Share your public key
	* `pbcopy < ~/.ssh/keyName.pub` to copy your public key to your clipboard
	* paste your key in a message to someone who administers the server


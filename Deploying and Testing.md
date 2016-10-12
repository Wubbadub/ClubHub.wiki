##Deploying and Testing
#####October 9, 2016
####Deploying New Code from Master Branch
Once logged into the `clubhub` user, run the following commands:  

* `cd /home/clubhub/ClubHub/`
* `git pull origin master`
* `npm install`
* `node server/main.js`  

Confirm that the program starts up (no error messages) and try performing:  

1. _GET_ request: [click here](http://138.68.47.4:8000/)
2. _POST_ request on [http://138.68.47.4:8000/newclub]()
	* use a tool like Chrome _Postman_ app to send a __x-www-form-urlencoded__ body with `"clubName"` set.
	<img src="./images/PostmanBasicPOSTTest.png" />
 
For the sake of rigour, I included a picture of a warning message I received when I ran `npm install`

<img src="./images/ClubHub-first-deploy-warning-message.png" />

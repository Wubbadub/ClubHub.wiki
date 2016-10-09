
#####October 7, 2016

- I cloned Brendon’s changes (commit 1979d5eaccd82f294734eae1624c306c9dae15c0)
- tried to run `main.js` but it failed because Express could not be found
	- Express was not listed as a dependency in `package.json`
- created & checked out a new branch: `endpoint-setup`
	- ran `npm install express —save` 
		- note that the `--save` option is necessary to put Express into `dependencies` in `package.json`
- ran `main.js` successfully and saw the errors logged upon requests to [http://localhost:8000/](url) that Brendon left a note about.
- Reading through some of the Express docs revealed that the __'errors' being printed are not actually errors__ -- when a routing function takes 3 arguments: the 1st=request object, the 2nd=response object, 3rd=callback function (named 'next' by convention). See [Express Middleware Functions](https://expressjs.com/en/guide/writing-middleware.html).
- Set up a basic GET request and basic POST request (see code repo for details)
- Tested using _Postman_ (Google App), see image below.

<img src="/Users/JC/Desktop/PostmanBasicPOSTTest.png" />


####Code-Style Notes
- consider following: [Crockford JS Code Conventions](http://javascript.crockford.com/code.html)
	- __semicolons__ (don't rely on semi-colon insertion!)
	- avoid single-line if-statements and don't omit curly braces:
		- helps avoid code-refactor bugs; nice format below:

				if(boolean){
					do_stuff();
					
				}else{
					do_other_stuff();
				}
- indentation: spaces instead of tabs (2 or 4 tabstop?)
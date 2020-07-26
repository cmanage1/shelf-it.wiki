# Welcome to the shelf-it wiki!

You can find build instructions on the [README.md](https://github.com/cmanage1/shelf-it/blob/master/README.md) file

Test cases are [here](https://github.com/cmanage1/shelf-it/wiki/Test-cases)

## How it works

Sign up:
* Firebase Auth API creates a new user with credentials
* A new user is added to the database with a document specific to them using Firestore API  <br />

Sign in:
* Firebase Auth API checks to see whether the user exists and changes Authorization State if exists <br />

Forgot password:
* Firebase Auth API sends a password reset link to the user's email  <br />

Change password:
* Firebase Auth API changes password of the signed in user  <br />

Search: 
* Google Books API call sends back a list of matched items to the search string  <br />

Add to library:
* Firestore document specific to the user stores the item object sent from Google Books API  
* Sends JavaScript alert as user feedback <br />

Remove from library:
* The item object is removed from the array containing items in Firestore database
* Sends JavaScript alert as user feedback <br />

Preview:
* The button redirects user to the link in item object <br />
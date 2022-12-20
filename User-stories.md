# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, first_name, last_name, preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a HomePage.
      * So that I can easily log out to keep my information secure.

## Playlist

### Create Playlist(s):

* As a logged in user, I want to be able to create a new playlist.
  * When I'm on the `/` page:
    * I can write and submit a new Playlist.
      * So that I can add song(s) I want to listen.

### Viewing Playlist(s):

* As a logged in user, I want to be able to view all playlist(s) that I created.


### Updating Playlist(s):

* As a logged in user, I want to be able to edit my playlist name by clicking an Edit button associated with the playlist:
  * When I'm on the `/`page: 
    * I can click "Edit" to make permanent changes to Playlist that I created.
* As a logged in user, I want to be able to add any songs I like to the playlist: 
  * When I'm on the '/songs/<songId>'
    * I can click "Add to playlist" button and select the playlist that I want to add. 
* As a logged in user, I want to be able to remove any songs out of playlist: 
    * I can click "Remove" button that next to song name to remove it. 


### DELETE Playlist(s): 
* As a logged in user, I want to be able to remove the playlist that I don't like

## Song 

### CREATE - UPLOAD A SONG 
* As a logged in user, I want to be able to upload a song. 
  * When I'm on the '' page
    * I can click "Upload" button and choose the audio file that I want to upload. 
### READ - PLAY/ VIEW SONGS 
* As a user, I want to be able to see all the songs on the platform. 

### DELETE - Remove the song(s)
* As a logged in user, I want to be able to delete the song that were uploaded by me. 

## Playbacks Control 

### PLAY 
* As a logged in user, I want to be able to play any songs on the platform. 

### PAUSE
* As a logged in user, I want to be able to pause playback.

### SKIP 
* As a logged in user, I want to be able to skip a song in the playlist.

### SHUFFLE PLAY
* As a logged in user, I want to be able to shuffle any playlist to mix up what plays next

## BONUS: 
### Search 
### Recommendation







    
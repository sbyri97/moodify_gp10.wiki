## Login/Logout

### Sign Up

* As an unregistered user, I want to be able to sign up for the website via a sign-up form, so I can use the site's functionality.

_**Acceptance Criteria**_

- [ ] There should be a modal pop up that shows the sign up form.
- [ ] The modal pop up should also have a link to login.
- [ ] The form modal should have a textbox for email, password, confirm password and full name.
- [ ] When the continue button is clicked the modal should close and should be redirected to splash page.

### Login

* As an unauthorized user, I want to be able to sign into my account, so that I can access the site's functionality specific to my account

_**Acceptance Criteria**_

- [ ] There should be a modal pop up that shows the login form.
- [ ] The modal pop up should also have a link to sign up.
- [ ] The form modal should have a textbox for email and password.
- [ ] When the login button is clicked the modal should close and should be redirected to splash page.

### Demo user

* As an unregistered user and unauthorized user, I would like to be able to sign in as a demo user, so that I can explore the site's functionality without signing up

_**Acceptance Criteria**_

- [ ] A demo user login button is clearly visible on both the /signup and /sign-in pages.

## Search

### Songs & Friends

* As a signed in user, I want to be able to use the search feature to find songs and other users.

_**Acceptance Criteria**_

- [ ] Clickable search button that brings up the search bar within a modal.
- [ ] Search modal should have moody cards.  
- [ ] The search modal should find by all songs, albums, or artists.
- [ ] The search modal should find users by full name and/or username.
- [ ] Search should populate data when a user stops typing in the search bar (onChange).

## Playlists

* As a signed in user, I want to be able to view, create, edit, and delete my playlists.

_**Acceptance Criteria**_

- [ ] Logged-in users should have a Playlist section on the left nav bar, as well as "Create Playlist" button. 
- [ ] The Playlist Detail page has buttons to add songs, edit a playlist title, and delete a playlist.
- [ ] Each playlist on the Playlist section of the navbar links to the Playlist detail page that lists all songs/details on a playlist.
- [ ] The Playlist detail page has a button to add songs to the playlist (brings up the search modal). 
- [ ] The Playlist detail page has a delete button on each song so users can delete a song from a playlist.
- [ ] Each playlist has a mood tag associated with it (optional)

## Moodtags (TO DO: we need to discuss this one as a group)

* As a signed in user, I want to be able to select my mood.

_**Acceptance Criteria**_

- [ ] There is a button on the splash page modal for logged in users to select their mood if they want. This brings them to the logged in splash/homepage with the selected mood theme as well as Moodify's mood playlists and the user's playlists associated with the selected mood tag. 
- [ ] If the user does not select a mood with the "not in the mood button" it brings them to the sad-themed (or happy-themed?) mood splash page.  
- [ ] The logged-in user moody splash page will be themed according to the selected mood. 

## Continuous Play

* As a signed in user, I want to be able to play/pause music without interruption anywhere within the application. 

_**Acceptance Criteria**_

- [ ] The Playbar should be visible from any page within the application. 
- [ ] The Playbar will display the play/pause button, the duration and current time spot of the currently playing song on a progress bar, the song name, artist name, album art. 
- [ ] A user can pause a playing song or play a paused song by clicking the play or pause button. 
- [ ] A user can go to a different time spot in the song by clicking or dragging along the progress bar.  
- [ ] A user can change the volume using volume controls.

## Following users

* As a signed in user, I want to be able to follow users and be followed by users. 

_**Acceptance Criteria**_

- [ ] In the search bar, any logged in user can search for another user.
- [ ] Once user is selected from search results, you will see their basic information(name, head icon, playlists).
- [ ] You can choose to click on "Follow" button next to their name to follow them or "Unfollow" button if you are already following them and wish not to.
- [ ] Logged in user can click on their own profile and see how many people follow them and their own playlists.


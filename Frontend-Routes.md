# User-facing routes
## `/`
As a logged out user, you should see the top 6 trending Records Titles on Vinyl, NAV bar with Sign in/up buttons & demo Sign in button, splash screen with styling.
* Sign in button onclick brings up modal
  * `POST '/'`
* Sign up button onclick brings up modal
  * `POST '/'`
* Demo Sign in button `GET '/records'`
* Record Titles can be clicked on `GET '/records/:id'`
  * non logged in users will have an option to sign up/in on the Record

## `/records`
Can only be accessed once logged in.
Shows Records with title, author, first 150 characters of Record body & image if provided. "Albums" button always appears, edit & delete button only if user is author of Record. (bonus: shows associated topic).
NAV bar on side, shows: feed, (bonus)albums, create record, user profile.
* Record clicked on `GET '/records/:id'`
* Feed button `GET '/records'`
* (Bonus)Albums `GET '/users/:id/albums'`
* Create Record Button
* User Profile Button

## `/records/:id`
Brings up specific Records page
* `GET '/records/:id'`
* Update button `GET'/records/:id/edit'`
* Delete button `DELETE '/records/:id'`
## `/records/new`
Brings up a form for a new Record by the logged in user.
* `GET '/records/new'`
* `POST '/records/new'`
## `/users/:id`
Brings up the logged in user's profile page, shows a list of user's records, name, and picture if applicable.
* `GET '/users/id'`

## BONUS
## `/topics/:id`
## `/albums`
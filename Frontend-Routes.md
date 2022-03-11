# User-facing routes
## `/`
As a logged out user, you should see the top 6 trending Records Titles on Vinyl, NAV bar with Sign in/up buttons & demo Sign in button, splash screen with styling.
* Sign in button onclick brings up model
  * `POST '/'`
* Sign up button onclick brings up model
  * `POST '/'`
* Demo Sign in button `GET '/records'`
* Record Titles can be clicked on `GET '/records/:id'`
  * non logged in users will have an option to sign up/in on the Record

## `/records`
* only can be accessed once logged in
Shows Records with title, author, first 150 characters of Record body & image if provided. "Albums" button always appears, edit & delete button only if user is author of Record. (bonus: shows associated topic).
NAV bar on side, shows: feed, (bonus)albums, create record, user profile.
* Record clicked on `GET '/records/:id'`
* Feed button `GET '/records'`
* (Bonus)Albums `GET '/users/:id/albums'`
* Create Record button `GET '/records/new'`
* User Profile button `GET '/users/:id'`

## `/records/:id`
Brings up specific Records page: 

## `/records/new`

## `/user/:id`

## `/topics/:id`

## `/albums`
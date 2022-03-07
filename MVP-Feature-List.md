# MVP List

A website where users can post music-related discussions, comment on discussions, follow and like specific feeds and users.

## New account creation, log in, log out, and guest/demo login
* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Users can't use certain features without logging in
* Logged in users are directed to their profile page
* Logged out users are directed to a page

## Hosting on Heroku

## Records
* Logged in Users can create records
* Record authors can edit their records
* Record authors can delete their records
* Anyone can view records
* Guest users cannot create records
  - Prompts log-in or sign-up model

## Comments
* Logged in Users can post Comments on Records
* Comment authors can edit their comment
* Comment authors can delete their comment
* Anyone can view comments

## Applause
* Logged in Users can applaud a record/comment
* Logged in users can un-applaud a record/comment
* Anyone can see the applause

## Follows
* Logged in Users can follow other users
* Followers can unfollow other users
* Anyone can view a user's follow list
* Guest Users cannot follow other accounts

## Feeds
* Generated on-load from followed accounts and recommended records
  - Recommended records are sorted by applause
  - Followed account records are sorted by creation date
* Anyone can view the feed
* The feed is updated after the user follows a user

## Bonus features
### Topics
### Albums
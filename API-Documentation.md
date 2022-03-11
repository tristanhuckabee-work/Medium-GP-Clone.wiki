# API-Routes
Vinyl uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Sign-in

## Sign-up

## Comments

**Logged in user can post a comment, edit a comment, and delete a comment on a record with visible confirmation without causing a refresh/redirect**.

- `POST '/records/:id/comments/:commentsId'`
- `PUT '/records/:id/comments/:commentsId'`
- `DELETE '/records/:id/comments/:commentsId'`

## Applauds

**Logged in user can applaud and unapplaud a record with visible confirmation without causing a refresh/redirect.**

- `POST '/records/:id/likes'`
- `DELETE '/records/:id/likes'`


# Sign In / Sign Up / Demo Sign In
**As a new User, I will view splash page to sign up.**
- A sign up button is present on the splash page.
- A modal should appear with a form to sign up.
- Should redirect the user to the Feed if successful.
- Missing / incorrect information should notify me of errors in my input.

**As a returning User, I will view splash page to sign in.**
- A sign in button is present on the splash page.
- A modal should appear with a form to sign in.
- Should redirect the user to the Feed if successful.
- Missing / incorrect information should notify me of errors in my input.

**As a demo User, I will view splash page to sign into a demo account.**
- A demo sign in button is present on the splash page.
- Should redirect the user to the Feed if successful.

# Records
**As a user, I want to create a Record to share my opinions with other users and receive clout.**
- On the Navigation Bar, a create record button is always present.
- Once clicked, should redirect the user to `/records/new`.
- A form for creating a new Record should appear, with optional media.
- A button to submit the form should appear.
- A button to cancel Record creation should appear.
- Should redirect the user to the Profile where the Record has been added.

**As a signed in user, I want to view my feed and records to engage with the community.**
- On the Feed, a list of Records should always be present.
- If user is the Record author, an edit and delete button are present on the record.
- If a Record is clicked, should redirect to the specific Record's page `/records/:id`.
- A button to Applaud the Record is present on the article.
- A form to Comment is beneath the Record.

**As a not signed in user, I want to preview a Record to a feel for the website.**
- On the splash page, a list of the top 6 Records is present.
- If a Record is clicked, should redirect to the specific Record's page `/records/:id`.
- A button to Applaud the Record is present on the article.
  - If clicked, a modal to sign in appears.
- A request to sign in replaces the form to Comment.

**As a Record's author, I want to edit my Record to correct mistakes.**
- On each of the user's Records, a button to edit is present.
- If clicked, should redirects to the Record Edit form.
- A form for editing a Record should appear, with optional media.
- A button to submit the form should appear.
- A button to cancel Record edits should appear.
- Should redirect the user to the Profile where the Record has been updated.

**As a Record's author, I want to delete my Record because I hate it now.**
- On each of the user's Records, a button to edit is present.
- A modal should appear to confirm the deletion.
- A button to confirm should appear.
- A button to cancel should appear.
- Upon successful deletion, the Record should be removed from the feed and my profile.

# Applause
**As a signed in user, I want to applaud a Record to show I liked the Record.**
- A button to applaud is present on each Record.
- On click, should add an applause to the Record.

**As a signed in user, I want to un-applaud a Record to show I don't like the Record now.**
- A button to applaud is present on each Record.
- On click, should remove an applause from the Record.

# Follows
**As a signed in user, I want to follow a user to keep my eyes on them.**
- A button is present on a user's profile page. (Not the current user's).
- Once Clicked, the user will be added to the current user's follows and the current user will be added to the followed user's followers.

**As a signed in user, I want to unfollow a user to stop following them.**
- A button is present on a user's profile page. (Not the current user's).
- Once Clicked, the user will be removed from the current user's follows and the current user will be removed from the followed user's followers.

# Comments
**As a signed in user, I want to create a comment on a Record to discuss the Record.**
- Below each Record, is a form to comment.
- Once filled and submitted, my comment should be added to the comments list below.

**As a user, I want to view the comments to see other users' reactions and opinions.**
- A list of comments is present below each Record's page.
  - If there are no comments, there's a note, 'Be the first to comment!'
- The Comments are sorted with most recent first.

**As a Comment's Author, I want to edit my comment to correct spelling.**
- On each of the user's comments, there is a button to edit the comment.
- Once clicked, a form appears to edit the comment.
- Once submitted, the updated comment should remain at its previous position in the comments.

**As a Comment's Author, I want to delete my comment to remove my comment.**
- On each of the user's comments, there is a button to delete the comment.
- Once clicked, a confirmation drop-down appears.
- A button to confirm appears.
- A button to cancel appears.
- Upon confirmation, the comment is removed from comments.
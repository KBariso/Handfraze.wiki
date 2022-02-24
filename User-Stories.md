## Users
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    - I would like to be able to enter my email, username, full name, and preferred password on a clearly laid out form.
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
- When I enter invalid data on the sign-up or login form, I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). 

### Acceptance Criteria
- [ ] Sign up button once clicked will show a form modal that will allow an unregistered user to sign up.
- [ ] Sign up errors are thrown if email is not correct format, password to short, or if email is already in use.
- [ ] Log in button once clicked will show a form modal that will allow an returning user to log in.
- [ ] Log in errors are thrown if user credentials are incorrect.
- [ ] Sign up and Login button will disappear once user has been logged in



## Phrases
- As a user, I want to be a able to view a page specifically for that phrase. (READ)
- As a logged in user, I want to be able to create new phrases. (CREATE)
  - On the `/phrase/new` page:
     - I can add a title, description, under what category the phrase falls in, and video link to make a phrase.
  - When I'm on the `/phrase/:phraseId` page:  (UPDATE/DELETE)
     - I want to be able to update/delete if I am the owner of the phrase.

### Acceptance Criteria
- [ ] READ - A page specifically for one phrase when on url `/phrases/id`
- [ ] CREATE - A form to create a new phrase on url `/phrases/new. Able to input a title, description, and video url.
- [ ] UPDATE - A button that allows the user of the phrase to edit the title, description, and video url dynamically
- [ ] DELETE - A button that allows the user of the phrase to delete the entire phrase and will redirect to the homepage.
- [ ] READ Pt2 - On home/splash page, categories are shown for user to navigate to a specific phrase


## Comments
- As a user, I want to be able to view all comments for a phrase (GET)
- As a logged in user, I want to write a comment for a phrase, so I can share my experience with others. (POST)
- As a logged in user, I want to be able to edit and delete any of my comments should I change my mind or want to fix a typo. (EDIT, DELETE)

### Acceptance Criteria
- [ ] READ - There is a comments section at the bottom of a specific phrase for that phrase
- [ ] CREATE - There is a textarea section and submit button which navigates back to the place where the comment will live (the page for the specific phrase).
- [ ] UPDATE - There is an edit button, once clicked will let the owner of that comment dynamically edit their comment.
- [ ] A save changes button after the user is done editing their comment.
- [ ] DELETE - There is a delete button if the user is the owner of the comment to delete their comment if they wish.
- [ ] Each comment contains the username of the author and their comment

## Search (Future Bonus)
- Any user, logged in or not, can use the search bar to search for keywords of a phrase that exist on the entire website. The search will return phrases that contain the searched term and display them toward the top of the page.
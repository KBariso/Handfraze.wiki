## Users
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    - I would like to be able to enter my email, username, full name, and preferred password on a clearly laid out form.

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

- When I enter invalid data on the sign-up or login form:
   - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). 


## Phrases
**View Phrase Page**
- As a user, I want to be a able to view a page specifically for that phrase. (GET)
- As a logged in user, I want to be able to create new phrases. (POST)
  - On the `/phrase/new` page:
     - I can add a title, description, under what category the phrase falls in, and video link to make a phrase.
  - When I'm on the `/phrase/:phraseId` page:  (UPDATE/DELETE)
     - I want to be able to update/delete if I am the owner of the phrase.


## Comments
**View Comment**
- As a user, I want to be able to view all comments for a phrase (GET)
Acceptance Criteria
- The page for a specific phrase, there is a comments section at the bottom.
- In the comments section, all of the comments for a phrase are displayed
- Each comment contains the username of the author and their comment

**Create Comment**
- As a logged in user, I want to write a comment for a phrase, so I can share my experience with others. (POST)
Acceptance Criteria:

**On the page for a specific phrase:**
- There is a textarea section at the bottom of the comments letting the user know they can leave a comment.

**On the comments form page:**
- The name of the phrase for which a user is leaving the comment is displayed.
- There is a textarea for user input with a default value in the textarea to prompt the user to leave their comment.
- There is a submit button which navigates back to the place where the comment will live (the page for the specific phrase).
 
**Edit and Delete Comments**
- As a logged in user, I want to be able to edit and delete any of my comments should I change my mind or want to fix a typo. (EDIT, DELETE)


## Search
- Any user, logged in or not, can use the search bar to search for keywords of a phrase that exist on the entire website. The search will return phrases that contain the searched term and display them toward the top of the page.
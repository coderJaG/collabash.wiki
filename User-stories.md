# User Stories



## Landing Page
* When on the / page:
* A logged out user should be able to:
    * View the landing page.
    * Create a new profile.
    * Log into an existing profile.
* A logged in user should be able to:
    * As an admin:
        * I can view my profile
        * I can edit my profile
        * I can view all active pots
    * As a user:
        * I can view my profile
        * I can edit my profile
        * I can add money to my collabash
        * I can remove money from my collabash
        * I can view the total in my collabash
        * I can view all active pots I am assocciated with
        * I can transfer money from my collabash to the pot
        * I can blind request to be added to a pot

## Viewing Users Page
* When on the /users page:
* A logged in user should be able to:
    * As an admin:
        * I can view all users
        * I can search for users
        * I can create a user
        * I can delete a user
        * I can add a user to a pot
        * I can remove a user from a pot
   
    * As a manager:
        * I can view all users 
        * I can search for users
       
    
    * As a user:
        * cannot view users page
* A logged out user cannot view users page regardless of role

## Viewing Profile Page
* When on the /users/:userId page:
* A logged in user should be able to:
    * As an admin:
        * I can view a user's profile
        * I can edit a user's profile
        * I can delete a user
        * I can add a user to a pot
        * I can remove a user from a pot
        * I can approve/deny a user's request to be added to a pot
   
    * As an manager:
        * I can view a user's profile
        * I can edit a user's profile

## Viewing Pots page
* When on the /pots page:
* A logged in admin should be able to:
    * view all active pots
    * view all inactive pots
    * create new pots
    * view pot's details.
    * delete a pot that is not yet active.
    * edit active pots.
    * delete a pot that is not yet active.
    * start/activate a pot.
    * stop/deactivate a pot.
    
* A logged out admin should not be able to view the pots page.
* A logged in user should not be able to view the pots page.
* A logged out user should not be able to view the pots page.
* A logged in user should be able to:
    * view pot's details for pots they are associated with.
    * Transfer money to pot that they are associated with.
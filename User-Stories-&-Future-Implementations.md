# User Stories
## Users
### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
  * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log in and allows me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.
***
## 1. Habits
### Create Habits
* As a logged-in user, I want to be able to create a new habit for myself
  * When I'm on the /my-dashboard page:
    * I can create a new habit and have it added to my Habits list

### Viewing Habits
* As a logged-in user, I want to be able to view my habits
  * When I'm on the /my-dashboard page:
    * I can view a list of all my habits
    * I can click on a single habit to open a modal and review the details of it.
      * So that I can easily keep track of what each habit involves

### Updating Habits
* As a logged-in user, I want to be able to update my habits
  * When I'm on the /my-dashboard page:
    * While viewing the details of a habit, I can also edit and save updated details
      * So that I can change my habits to suit my lifestyle, goals, and circumstances

### Deleting Habits
* As a logged-in user, I want to be able to delete habits I no longer need or want
  * When I'm on the /my-dashboard page:
    * While viewing the details of a habit, I can scroll to the bottom of the modal and click the "Delete this habit" button to remove the habit from my list
      * So that I can change my habits to suit my lifestyle, goals, and circumstances

## 2. Dailies
### Create Dailies
* As a logged-in user, I want to be able to create a new daily task for myself
  * When I'm on the /my-dashboard page:
    * I can create a new habit and have it added to my Dailies list

### Viewing Dailies
* As a logged-in user, I want to be able to view my dailies
  * When I'm on the /my-dashboard page:
    * I can view a list of all my dailies
    * I can click on a single daily to open a modal and review the details of it.
      * So that I can easily keep track of what each daily involves and how often to repeat it

### Updating Dailies
* As a logged-in user, I want to be able to update my dailies
  * When I'm on the /my-dashboard page:
    * While viewing the details of a daily, I can also edit and save updated details
      * So that I can change my daily tasks to suit my lifestyle, goals, and circumstances

### Deleting Dailies
* As a logged-in user, I want to be able to delete dailies I no longer need or want
  * When I'm on the /my-dashboard page:
    * While viewing the details of a habit, I can scroll to the bottom of the modal and click the "Delete this daily" button to remove the task from my list
      * So that I can change my daily tasks to suit my lifestyle, goals, and circumstances

## 3. Custom Avatars
### Creating an Avatar
* As a logged-in user, I want to be able to create and customize my avatar to reflect my unique style
  * When I'm on the /my-profile page:
    * I can view my profile details and click a button at the top that says "Customize Avatar"
    * I can scroll through a variety of options to customize my character's skin tone, outfit, and background color

### Viewing an Avatar
* As a logged-in user, I want to be able to view my current avatar
  * When I'm on the /my-profile page or the /my-dashboard page:
    * I can view my avatar in the top right corner of the page

### Updating an Avatar
* As a logged-in user, I want to be able to update my avatar
  * When I'm on the /my-profile page or the /my-dashboard page:
    * I can click on my avatar or the "Customize Avatar" button to get to the customization options

## 4. To-Dos
### Create To-Dos
* As a logged-in user, I want to be able to create a new to-do for myself
  * When I'm on the /my-dashboard page:
    * I can create a new to-do and have it added to my to-do list

### Viewing To-Dos
* As a logged-in user, I want to be able to view my current to-dos
  * When I'm on the /my-dashboard page:
    * I can view a list of all my to-do tasks
    * I can click on a single to-do to open a modal and review the details of it.

### Updating To-Dos
* As a logged-in user, I want to be able to update my to-dos
  * When I'm on the /my-dashboard page:
    * While viewing the details of a to-do task, I can also edit and save updated details
      * So that I can change my to-dos to match what I need to get done that day

### Deleting To-Dos
* As a logged-in user, I want to be able to delete to-dos I no longer need or want
  * When I'm on the /my-dashboard page:
    * While viewing the details of a to-do, I can scroll to the bottom of the modal and click the "Delete this to-do" button to remove the task from my list
      * So that I can get rid of to-dos that have been canceled or no longer match what I need to get done that day

## Bonus Features
### 5. Drag and Drop
* Logged-in users will be able to drag and drop habits, dailies, and to-dos to re-arrange their lists

### 6. Leveling Up
* Upon successful completion of a habit, daily, or to-do task, logged-in users will be able to gain experience points and level up to improve their stats

## Future Implementations
### 7. Questing with Friends
* Logged-in users can add friends to a group/party and complete quests together by sticking to their habits, dailies, and to-dos
* Logged-in users can gain achievements through questing

### 8. More Customization Options
* Logged-in users will have more options for customizing their avatars and building their stats
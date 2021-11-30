## Users
### Home page
* As a user visiting the website for the first time, I want to clearly understand the services the website provides.
  * When I'm on the `/` page:
    * I would like a summary of the website functions and relevant links highlighting the features of the website.
    * So that I can quickly decide if I want to sign up. 
   
* As a user visiting the website for the first time, I want to easily locate the sign up button. 
  * When I'm on the `/` page:
    * I would like to see sign-up button on the navigation bar.
      * So that I can easily register as a user on the website.

### Sign up
* As an unregistered user, I want to quickly sign up for the website through a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to enter my first name, last name, email, username, and password in a simple, clearly laid-out form.
    * Upon successful completion of the form, I would like the website to take me to my account dashboard.
      * So that I can seamlessly start using the website.
    * When I enter invalid information in the sign up form:
      *  I would like the website to inform me of the errors but display all form entries except the password
         * So that I can easily correct the invalid data without needing to refill the valid entries.
* As a registered user, I would like the website to inform me that I have already signed up with the given email.
  * I can log in via the Log in link on the sign up page.

### Log in
* As a registered and an unauthorized user, I want to log in to the website through a login form.
  * When I'm on the `/login` page:
    * I would like to enter my email and password in a login form.
      * Upon successful completion of the form, I would like the website to take me to my account dashboard.
    * When I enter invalid credentials:
      * I want the website to display error messages.
        * So that I can enter the correct credentials and log in.
* As an unregistered and an unauthorized user, I can access the sign up form via the sign up link in the log in page.

### Log out
* As a logged in user, I want to log out through a log out button on the dashboard's side bar.
  * When I click on the logout button, I want to be redirected to the splash page.
    * So that my information stays secure from other users.
    * I can log back in if necessary.

### Demo user
* As an unregistered and an unauthorized user, I would like to test the features of the website as a guest user without having to sign up or log in.
  * When I'm on the home page:
    * I can temporarily login to the website like a normal user through the `Demo User` button.
      * The `Demo User` account will have a prepopulated set of entries and journals that I can use to test the functionality of the website.

## Entries
### Create entries
* As a logged in user, I want to be able to create new entries by clicking on any of the following:
  * `Create New Entry` in the side navigation bar.  
  * As a new user - clicking on the `Create new entry` card in `Recent Entries` on the dashboard.
    * Upon successful creation, I should be redirected to the details of the newly created entry.

### View entries
* As a logged in user, I can view all my entries by clicking on:
  * `Entries` in the side navigation bar.
  * `Entries(number)` card in `Recent Entries` on the dashboard.
* As a logged in user, I can view the entries of a specific journal:
  * By clicking on `Journals` in the side navigation bar and then selecting a journal from the list of journals.

### Entry details
* As a logged in user, I would like to see a detailed view of the entries.
  * When I click on an entry, I'm redirected to a page that shows the complete entry and its details.
    * I can edit or delete the entry or move the entry to a different journal.

### Edit entries
* As a logged in user, I would like to edit my entries.
  * When I click on an entry, I'm redirected to a page that shows the entry details and an `edit` icon.
    * I can edit the entry title, entry content, choose any journal.
    * I can click on `Update` button to save the changes.

### Delete entries
* As a logged in user, I want to delete the entries that are no longer relevant.
  * When I click on an entry, I'm redirected to a page that shows the entry details and an `delete` icon.
    * I can click on the `delete` icon to permanently the entry.

## Journals
### Create journals
* As a logged in user, I want to be able to create new journals by clicking on:
  * `Create New Journal` in the side navigation bar.

### View journals
* As a logged in user, I can view all my journals by clicking on:
  * `Journals` in the side navigation bar.
  * `Journals(number)` card in `Recent Journals` on the dashboard.

### Journal details
* As a logged in user, I can view the details of a specific journal:
  * By clicking on `Journals` in the side navigation bar and then selecting a journal from the list of journals.
    * I can also edit or delete the journal.

### Edit journals
* As a logged in user, I would like to edit my journals.
  * When I click on an journal, I'm redirected to a page that shows the journal details and an `edit` icon.
    * I can edit the journal name.
    * I can click on `Update` button to save the changes.

### Delete journals
* As a logged in user, I want to delete the journals that are no longer relevant.
  * When I click on an journal, I'm redirected to a page that shows the journal details and an `delete` icon.
    * I can click on the `delete` icon to permanently the journal and its entries.

## Search
* As a logged in user, I want to be able to search for entries and journals using keywords typed into a search field in the side navigation bar.
  * When I enter the search term in the search bar and press the enter key:
    * The entries and journals containing the keywords are displayed.
    * When no entries or journals match the search term, a message 'Sorry, no results found.' is displayed.

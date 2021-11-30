## `/`
* Logged out user
  * Displays the splash page containing relevant site information, login, signup , and demo user buttons.
* Logged in user
  * Displays the user dashboard containing recent entries and journals, and a side bar with relevant links to navigate the site.

## `/login`
* Logged out user
  * Displays the log in form

## `/signup`
* Logged out user
  * Displays the signup form.

## `/:username/dashboard`
Displays the logged in user's dashboard 
* Contains recent entries and journals, and a side bar with relevant links to navigate the site.

## `/:username/entries`
Displays the logged in user's entries

## `/entries/:entryId`
* Logged in user
  * Displays the details of an entry

## `/entry/new`
* Logged in user
  * Displays a form to create a new entry

## `/edit/entry/:entryId`
* Logged in user
  * Displays a form to edit the details of an entry

## `/:username/journals`
Displays the logged in user's journals

## `/journals/:journalId`
* Logged in user
  * Displays the list of entries belonging to a journal

## `/journal/new`
* Logged in user
  * Displays a form to create a new journal

## `/edit/journal/:journalId`
* Logged in user
  * Displays the form to edit the name of a journal

## `/search`
* Logged in user
  * Displays the results of a search term


# User
* GET /users/:id - Fetches a specific user
* POST /users - Adds a user to the database

# Entry
* GET /entries/:user_id - Fetches entries of the logged in user
* POST /entries/ - Adds a new entry to the entries table
* PUT /entries/:id - updates an existing entry
* DELETE /entries/:id - Deletes an existing entry from the entries table

# Journal
* GET /journals/:user_id - Fetches journals of the logged in user
* POST /journals/ - Adds a new journal to the journals table
* PUT /journals/:id - updates an existing journal
* DELETE /journals/:id - Deletes an existing journal from the journals table
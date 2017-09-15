General Layout
* Normalize input forms (some have "form-signin" types
* error handling on pages needs to be normalized

General Variables
* Athlete Model: change all relations to fname to first_name and lname to last_name

athlete_form/: 
* gender: add select box
* showweight: fix functionality
* highrisk: fix functionality
* bodyfat: show?
* gradyr: update to only refect year (no day or month)
* passcode: limit length to 7 characters
* fix error handling

athlete_detail
* Use Modal for updating instead of redirected to new page


athleteController:
* Delete athlete weight history when deleting a profile

Database
* add ability to associate a new athlete with a school



General Layout
* Normalize input forms (some have "form-signin" types
* error handling on pages needs to be normalized

General Coding
* Athlete (model): change all relations to fname to first_name and lname to last_name
* app.js: update express-validator methods

Page: athletes
* **Outsource:** Add table view for athletes (Filter, Columns (show/hide), search functionality)
* **Next Rev:** Add report functionality
* **Next Rev:** Add ability upload athletes by excel

Page: athlete_detail
* Use Modal for updating instead of redirected to new page
* Fix 'showweight' & 'highrisk' sliders
* Fix format for sport, birthday, School
* Implement a school capability to show a user only athletes associated with their school
* **Outsource:** Add graph to display weight history (last week, month, 6-months, year)

Page: athlete_form
* gender:~~fix functionality~~
* showweight: ~~fix functionality~~
* highrisk: ~~fix functionality~~
* bodyfat: add field (%)
* gradyr: ~~update to only refect year (no day or month~~
* passcode: ~~max length to 7 num~~, min length to 7 num, add "xxxxxx"
* fix error handling
* add multi-select (delete, edit)

Page: Create Report
* Add Button: Save as template or choose option
* Field: Select Athletes - Add Select All button, Select by user characteristic (dropdown with options)
* Field: Include Figures: change name to 'Create Figure' and use the same concept as 'Add Athlete field', add option for table/figure
* Graph Options: Weight vs. Time, Weight (%) change vs. Time, Weight (#) change vs. Time. Data: Save & Pre/Post Data selected based on Figure options. 
* Include Characteristics: Select by user characteristic (dropdown with options)
Server: athleteController
* Delete athlete weight history when deleting a profile
* Date(s): Add time range
Database
* add ability to associate a new athlete with a school

Page: View Report
* Add Button: Print, Email 

Page: Settings
* ~~add Initial/Exit & Initial/Initial messages~~
* add Warning Section: delete all athletes
* Add 'Add Insights Field': 
* Add 'Notificatoin Field': include phone/email fields
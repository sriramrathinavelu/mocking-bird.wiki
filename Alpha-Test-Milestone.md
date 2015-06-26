## Aim
* End user can register and take test.
* He will have three companies and two positions to choose from.
* There will be 10 * 6 = 60 questions
* He can have unlimited tests (three questions for each test)

## Modifications Needed
* Change to "Quick Test" and "Advanced Test" (__DONE__)
* Advanced test page design (parameters: number of questions, start date time and end date time) (__DONE__) (Need Comments)
* Prevent database corruptions of any sort (__DONE__)
* Submit test options (Self evaluation / anonymous evaluation / targeted evaluation) (__DONE__)
* Interface for evaluation (__DONE__)
* Login page for evaluation (__DONE__)

## Post Modifications
* Sign up page label for wide screens (__DONE__)
* Sign up redirects to login page with redirection url set (__DONE__)
* Some page -> Login page -> Sign up page -> login page should redirect to some page again (__DONE__)
* Retype password 
* Log out works only in home page (__DONE__)
* Evaluation pass / fail / submitted badges (__DONE__)
* Buttons for clock in advanced test page (__DONE__)
* Autocomplete combo box for companies (__DONE__)

## Backlog
* E-mail notifications when a test or result is due/available
* Get started page
* Terms and conditions only once to be shown to user
* Up vote, Down vote and favorite buttons for quick test (__DONE__)
* Labeling for questions.....
* Package options for the user
* Private repository after Beta Release (__DONE__)
* Profile page for Mentors
* Prompt for username somehow when a user logs in through facebook
* Searching by test name in (history/saved/scheduled)
* Permissions for Mentors (partly __DONE__. Integration with LinkedIn remains)
* Permissions for Admin Page
* Moderators audit
* test defaults at Company/position Level
* Users can rate mentors
* Option to evaluate in history page

## Backend Backlog
* Clean up workspace and options to build css, js and minify images
* All date time should be stored as UTC in the database

## Shelved
* Brokerage a phone interview
* Web conf interviews
* Classification algorithm to customize test in schedule test 
* Framework for holding arbitrary tests

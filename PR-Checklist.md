This is a checklist of automated and manual tests that need to be run for each PR before approving any PR

### Authentication
- [ ] Log in with a student, teacher and admin account.
- [ ] register new user (Try to log in without validation, validate email and log in)
- [ ] reset password
### Unit Tests
- [ ] log in as admin and run all automated tests.
### Teacher
- [ ] add/remove students
- [ ] add/remove classes
- [ ] check class and student lists
- [ ] go into database and check that all access privileges are restored and above tests are shown in the database
### Questions
- [ ] make sure that on `select.html` the correct and wrong answer to questions gives correct response
### Logging
- [ ] check to make sure no errors that were not expected were thrown

This page lists the goals and tasks for LearnSQL Checkpoint C2. Tasks completed in this checkpoint contribute to second release of LearnSQL with the primary goal of resolving bugs. New features and enhancements to existing functionality will be of secondary focus.
## Bugs
### Front-end Bugs
- [ ] When registering a new account, if a user presses <kbd>Enter</kbd> instead of `Register`, the following error message appears: `User Or Password Is Incorrect`. [Issue: #55](https://github.com/KevinKelly25/LearnSQL/issues/55) 
- [ ] The navbar on some of the pages does not collapse when the size of the browser window is resized down.
- [ ] On the homepage when the browser window is resized down, the page content overlaps.
- [ ] Some of the pages are missing the LearnSQL branded footer and on other pages, the footer overlaps the page content.
- [ ] Some buttons which link to pages return an HTTP error 404.
- [ ] The Semantic UI stylesheet uses conflicting font sizes compared to other pages which do not include this stylesheet.
- [ ] Some navigation tabs are missing from certain pages.
- [ ] If a user manually navigates to `http://localhost:3000/views/`, an unstyled version of the homepage is displayed.
- [ ] If a user manually navigates to a page requiring authorization without logging in, the page is displayed without content. Without user login, the server should redirect to an error page.
- [ ] Any pages which use AngularJS do not display or function correctly in Internet Explorer 11. [Issue: #59](https://github.com/KevinKelly25/LearnSQL/issues/59)

### Back-end Bugs
- [ ] On the `contact.html` page, when the submit button is clicked, an email is sent regardless of whether the user filled in all of the fields. [Issue: #72](https://github.com/KevinKelly25/LearnSQL/issues/72)
- [ ] Alert messages need proper formatting and content.

## New Features and Other Enhancements
### Class Section
- [ ] Make it possible to edit class information
- [ ] Connect `teacherClass.html` and `studentClass.html` to `tables.html`

### Profile Section
- [ ] Make it possible to edit user information 

### Move Some Node.js Functions to DB and DB issues
For better portability and performance we have decided to move as many functions as possible to the LearnSQL database. To do this we will have to find the best methods of creating and manipulating multiple databases. Also, for security we will have to decide how we will do hashing and comparing of hashed values.
- [ ] Use Schema qualifiers before each function and table. For example `userdata_t` should be `LearnSQL.userdata_T`
- [ ] Create Class
- [ ] Drop Class
- [ ] Add Student
- [ ] Create User
- [ ] Login
- [ ] Get Classes

### Login
- [ ] Verification tokens for forgotPassword and EmailVerification should be considered invalid after a specified amount of time. Consider making configuration file for this and similar attributes. [Issue #43](https://github.com/KevinKelly25/LearnSQL/issues/43)
- [ ] Add Forgot Username [Issue #44](https://github.com/KevinKelly25/LearnSQL/issues/44)

### Tests
- [ ] Develop Unit tests for any the SQL functions created. [Issue 14](https://github.com/KevinKelly25/LearnSQL/issues/14)
- [ ] Develop Load test to see how the webapp/db reacts under load. [Issue #34](https://github.com/KevinKelly25/LearnSQL/issues/34)
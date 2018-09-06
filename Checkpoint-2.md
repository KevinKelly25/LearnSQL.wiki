This page lists the goals and tasks for LearnSQL Checkpoint C2. Tasks completed in this checkpoint contribute to second release of LearnSQL with the primary goal of resolving front-end and back-end bugs.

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

### Back-end Bugs
- [ ] On the `contact.html` page, if a user submits the form without entering content in each textbox, an e-mail is still sent. Initially an error is displayed which acknowledges this, but after a few seconds, the e-mail sends.
- [ ] Alert messages need proper formatting and content.
- [ ] Allow users to edit their personal information on the `profile.html`
- [ ] Add and revise current administrator unit tests


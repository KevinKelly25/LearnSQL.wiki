# WCDB Server Setup (localhost)

Step 1: Install postgreSQL, should work with all versions but tested with 9.6
* Make sure to have the user set to postgres
* Set the password up as “password”
* Listen with port 5432, which is the default
* Create a Database named WCDB (make sure the WCDB is capitalized, have to do through pg4admin. We have to change the files and swap the database to wcdb lowercase)

Step 2: Connect to the WCDB database
* This can be achieved with: C:\"Program Files"\PostgreSQL\9.6\bin\psql.exe -U postgres -d WCDB
* Change root if necessary, depending on installation folder

Step 3: Run the db prep scripts with (will have to change file path to match your own)
* \i ‘C:\Users\Kevin\...\WCDB\DBPrep\create.sql’
* \i ‘C:\Users\Kevin\...\WCDB\DBPrep\populate.sql’

Step 4: install node.js which will come with npm
* https://nodejs.org/en/download/

Step 5: navigate to the WCDB folder with powershell or cmd

Step 6: type and then enter:
* npm install

Step 7: type and then enter:
* npm start

Step 8: go to http://localhost:3000/ and the web server should be running properly

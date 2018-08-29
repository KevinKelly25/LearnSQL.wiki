# LearnSQL Server Setup (localhost)

## Step 1: Install [PostgreSQL](https://www.postgresql.org/) 
The recommended interactive installer is distributed by EnterpriseDB and can be found [here](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads). LearnSQL is designed using versions 9.6 and 10.4, on a Windows 10 x86-64 environment, but may work with older versions and other platforms.

* Run the installer as an administrator if not prompted.
* The installation directory can be left as the default, although this may be changed with no side-effects.
* Leave the default selections for components.
* The default data directory can be left as the default, although if the installation directory was changed, append to it a child `\data` directory.
* Set the password to: `password`.
* Set the server to listen to port `5432`, which is the default.
* The locale can be left as the default.
* When the files have completed installing, the installer can be closed without launching StackBuilder.

## Step 2: Create the required databases
* Open an administrator command prompt and navigate to the installation directory for PostgreSQL. 
     Example installation directory: `C:\"Program Files"\PostgreSQL\10\bin`
* Type, `psql -U postgres`, where `postgres` is the default user.
* Enter the password defined during the installation process. Ignore errors regarding displaying 8-bit characters.
* Now type the following statements to create the databases:
     `CREATE DATABASE learnsql;`
     `CREATE DATABASE questions;`
     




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

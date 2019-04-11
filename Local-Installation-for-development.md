# Setting up CBSDB Locally for Development:
## Install postgreSQL:
Based on [Django Girls](https://tutorial-extensions.djangogirls.org/en/optional_postgresql_installation/)
### Windows (I have not tested, yet)
* Download and install newest appropriate version - [EDB PostgreSQL](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads#windows)
* Then follow the instructions available here: http://www.postgresqltutorial.com/install-postgresql/. 
* Set the PATH in Windows Cmd:
  - Run (Use the 'install path'\bin if not same as here): `setx PATH "%PATH%;C:\Program Files\PostgreSQL\9.3\bin"`
    + You can paste things into the Command Prompt by right clicking and selecting Paste
  - You should see the message SUCCESS: Specified value was saved.
  - Close and reopen Cmd
### Mac OS X
* Download and install - [Postgres.app](http://postgresapp.com/)
* Add it to your PATH in your ".bash_profile" or whatever your preferred PATH management method is:
  
  `export PATH=/Applications/Postgres.app/Contents/Versions/latest/bin:/etc/paths.d/postgresapp:$PATH`

  Remember to `source ~/.bash_profile` or restart your terminal
 
  Test with `which psql`

### Linux (I have not tested, yet)

#### Ubuntu
`sudo apt-get install postgresql postgresql-contrib`
#### Fedora
`sudo yum install postgresql93-server`
#### Cent-OS
`sudo yum install postgresql93-server` <- need to check this

## Create the database for testing (we will add example data later on) <- I have not made this yet but I think it is a good plan
## Also maybe write a script to do all this???????

* In Cmd on windows or the terminal on mac and linux run: `psql`
  - If psql is asking you for a password, try: 'psql -U <username> -W'
* You should get something like (which means you are sending commands to PostgreSQL):
  
  ```bash
  $ psql

  psql (9.3.4)
  
  Type "help" for help.
  
  #
  ```

* Create the Admin user: `CREATE USER cbsdb_admin;` ('cbsdb_admin' is the user name Django will use to access the DB)
  - You can change the user name if you change it in the Django setup but **Do Not** use accented letters or whitespace 
* It should return '# CREATE ROLE'

Now it's time to create a database for your Django project:

# CREATE DATABASE djangogirls OWNER name;
Remember to replace name with the name you've chosen (e.g. bozena_maria). This creates an empty database that you can now use in your project. If it goes well, you should get CREATE DATABASE response from the console.

Great - that's databases all sorted!



## Get Django App

* Clone from github
* Make Virtual Environment (need [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/install.html) make sure python >= 3.6):
  `mkvirtualenv cbsdb`
* Install prereqs
  
* Install Requirements:
  `pip install -r requirements/local.txt`

fix psycopg issue....

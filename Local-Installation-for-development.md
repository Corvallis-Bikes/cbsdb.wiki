# Setup CBSDB Locally:
## Install postgreSQL:
Based on [Django Girls](https://tutorial-extensions.djangogirls.org/en/optional_postgresql_installation/) - **need to rewrite just copied and pasted right meow....**
### Windows
The easiest way to install Postgres on Windows is using a program you can find here: http://www.enterprisedb.com/products-services-training/pgdownload#windows

Choose the newest version available for your operating system. Download the installer, run it and then follow the instructions available here: http://www.postgresqltutorial.com/install-postgresql/. Take note of the installation directory as you will need it in the next step (typically, it's C:\Program Files\PostgreSQL\9.3).

Mac OS X
The easiest way is to download the free Postgres.app and install it like any other application on your operating system.

Download it, drag to the Applications directory and run by double clicking. That's it!

You'll also have to add the Postgres command line tools to your PATH variable, what is described here.

PATH=/Applications/Postgres.app/Contents/Versions/latest/bin:/etc/paths.d/postgresapp:$PATH                           # Postgress



Linux
Installation steps vary from distribution to distribution. Below are the commands for Ubuntu and Fedora, but if you're using a different distro take a look at the PostgreSQL documentation.

Ubuntu
Run the following command:

sudo apt-get install postgresql postgresql-contrib
Fedora
Run the following command:

sudo yum install postgresql93-server



* Clone from github
* Make Virtual Environment (need [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/install.html) make sure python >= 3.6):
  `mkvirtualenv cbsdb`
* Install prereqs
  
* Install Requirements:
  `pip install -r requirements/local.txt`

fix psycopg issue....

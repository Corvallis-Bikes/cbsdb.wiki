For now this is just a set of notes on how to do certain things necessary to contribute. Hope to make this into a nice guide maybe even including installing py locally and such...

This project was set up with cookiecutter and developed using many of the standards stated in [Two Scoops of Django](https://www.twoscoopspress.com/products/two-scoops-of-django-1-11)

## Need to talk about our coding standards:
Documenting

Commenting

Testing - Strive for 100% unit test coverage


What else??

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





# Setup CBSDB for production (also on your server):

Setup docker:
https://github.com/dwyl/learn-docker
* [Mac](https://docs.docker.com/docker-for-mac/install/)
* [Windows](https://docs.docker.com/docker-for-windows/install/)
* [Linux](https://www.docker.com/community-edition)

Its big and will take some time.

Once installed check Docker:
`docker version` > 18
`docker run hello-world`

On Linux (included in Mac and PC) install  Docker Compose
`sudo pip install docker-compose`


to look at for docker:
https://wsvincent.com/django-docker-postgresql/

https://blog.theodo.fr/2015/04/docker-and-virtualenv-a-clean-way-to-locally-install-python-dependencies-with-pip-in-docker/

https://docs.docker.com/docker-hub/builds/link-source/
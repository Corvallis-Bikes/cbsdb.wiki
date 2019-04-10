For now this is just a set of notes on how to do certain things necessary to contribute. Hope to make this into a nice guide maybe even including installing py locally and such...

# Setup CBSDB Locally:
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
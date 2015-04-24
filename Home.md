Welcome to the cs373-idb wiki!

# The Periodic Table Project

by
**Team Elementalists:**


    Jose Bigio

    Logan Bishop

    Aizhuldyz Gabbassova

    Nathan Giles

    Colin Murray

    Tehreem Syed

## Project site: 
http://theperiodictableproject.me

## Changes for v.2 (4/9/2015)
* Updated UML diagram and updated documentation to reflect new database structure.
* Documented data collection process including source sites for information.
* Documented data base setup, as well as structuring of flask models.
* Documented use of SQLAlchemy for creation of database.
* Added simple guide to working with Posgres.
* Detailed API structure.

## Changes for v.3 (4/23/2015)
* Added documentation on the searching infrastructure for the website.
* Added commentary on our sister groups API
* Documented the creation of the timeline
* Documented creation of quizzes

## Usage for Flask Model:

1. Pull from the master repository.


2. Setting up virtual environment and  installation:
   

   If virtualenv is not installed, then install it using :


        $ sudo apt-get install python-virtualenv


3. Next a virtual flask environment needs to be created:

   
  run the following command on the root directory


  `$ virtualenv flask`
 

  Lastly, all flask dependencies must be installed:

  
  `$ flask/bin/pip install flask`

  `$ flask/bin/pip install flask-login`

  `$ flask/bin/pip install flask-openid`

  `$ flask/bin/pip install flask-mail`

  `$ flask/bin/pip install flask-sqlalchemy`

  `$ flask/bin/pip install sqlalchemy-migrate`

  `$ flask/bin/pip install flask-whooshalchemy`
  
  `$ flask/bin/pip install flask-wtf`
  
  `$ flask/bin/pip install flask-babel`
  
  `$ flask/bin/pip install guess_language`
  
  `$ flask/bin/pip install flipflop`

  `$ flask/bin/pip install coverage`

## Test Model:
  Either run them from the rackspase repo using:
      `http://104.239.138.103/testexecute/`
  
  Or:

  Run the following after following the steps outlined above in the root directory

     `$ ./tests.py`
 
 ## Dependencies:

    Python 2.7 (using Flask’s internal python version)

    Twitter Bootstrap
 
    Flask 0.10.1

    Jinja Templating 

    Rackspace Server 

    Postgres SQL

    SQLAlchemy

    Caffeine

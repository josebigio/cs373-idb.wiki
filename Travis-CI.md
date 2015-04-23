# Travis CI

Our repository is built and tested using Travis CI, a continuous integration tool.  Every push to Github is validated to make certain it doesn't introduce new errors that may break the system.  

Continuous Integration is rapidly becoming a must have for software communities large and small.  It can be a bit tedious.  Luckily we have tools like Travis CI that seek to make the process as strait forward as possible.

***

## Register with travis CI

***

Of course, the first step of using Travis is to register your account.  You can sign in with your Github account which makes your life a lot easier, as it will automatically populate a list of your repos, allowing you to simply flip a switch to enable Travis CI on that repository.  Navigating to this page will grant you a view something like this: 

![travis_setup](https://colinmurraycs373.files.wordpress.com/2015/04/travis_setup.png?w=300)

Once you've "flipped the switch" on your repo the next step is creating the .travis.yml file.

***


## Creating the .travis.yml<

***

The .travis.yml (yet another markup language) file defines the steps that will be taken to set up the environment, build the project, and run any additional scripts that might be important.  There are a good deal of ways to configure this to the particular needs of the project, many of the settings we won't need to use for our purposes.

To start, we'll have to specify the version of the python interpreter we're using (2.7 in our case):

'''language: python
python:
  - "2.7"
'''

###Dependencies<

With the correct interpreter we can now install the list of dependencies for our flask project. The install tag is used here, followed by the dependency we wish to install. A basic example would be:

'''# command to install dependencies
install: pip install Flask
'''

It's a bit cumbersome to repeat this line a dozen or so times to install the complete list of python dependencies for the project. Luckily we can install them all with one pip command using a requirements file. The command then becomes:

'''# command to install dependencies
install: pip install -r requirements.txt
'''

To create this requirements file from your current environment on the server, simply enter the following within the server command line (you may need to activate the virtual environment if one has been set up before doing this):

'''$ pip freeze &gt; requirements.txt
'''

A snippet from the requirements file looks something like:

'''# requirements.txt
Flask==0.10.1
Flask-SQLAlchemy==2.0
SQLAlchemy==0.9.9
Jinja2==2.7.3
coverage==3.7.1
...
'''

###Postgres Database

A final dependency that will be important for running our unit tests is configuring a postgres database on the travis vm. By default, the build environment will have version 9.1 running already. Creating a database for your application requires just an extra line in your .travis.yml (in this case making a database named test_db):

'''
before_script:
  - psql -c 'create database testing_db;' -U postgres
'''

###Scripts<

We can specify scripts to be run which can be used to both run our unit tests, and in our case perform extra tests such as verifying our file structure and automatically adding the latest git.log file to our repository. For a very basic way to run our unit tests, you can use [nosetests](https://nose.readthedocs.org/en/latest/) and the script travis yml key:

'''# command to run tests.py
script: nosetests tests.py
'''

An exit code from this command not equal to 0 will fail the travis test build. You can specify your own scripts to run with more advanced commands likes so:
'''# command to run shellscript.bash
script: bash shellscript.bash
'''

###Environment variables

It may be necessary to specify some environment variables for reference in the scripts you create. To do this travis provides the env key.
'''# Sets 2 environment variables
env:
  - ENV_VAR=env_variable1
  - ENV_VAR2=env_variable2
'''
Additionally, variables can be marked "secure", which will encrypt the content and hide their value from the corresponding export line in the build. This can be used to expose sensitive data, like API credentials, to the Travis CI build. We will use it here to allow travis push access to the github to automate creation of mandatory files.

### Adding github push support.

For our purposes, we would like our travis build to also have push access to our github repository. Since we cannot simply have it push without an account, the best solution will be to create a [OAuth token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/). In order to encrypt the oauth token so it isn't publicly broadcasted to the world, follow this [guide](http://docs.travis-ci.com/user/encryption-keys/), the output of which you will insert under the secure tag like so:

'''
# Sets encrypted environment variable

env:
  global:
    secure: "ABC5OwLpwB7L6Ca...."
'''

The environment variable for this token can now be referenced within any scripts run, allowing the travis server push permissions (if said permissions were granted to the token). Be careful though, if travis is set to build on every push to your repo this will be problematic. It's own push may trigger another travis build, resulting in an endless cycle.  To circumvent this travis must push to a branch which you configure the travis listener to ignore.  You can do this by adding "branches: except:" keys to the yml like so:

'''
Specifying travis to ignore any push events made to this branch
branch:
  except: [branch-name]'''

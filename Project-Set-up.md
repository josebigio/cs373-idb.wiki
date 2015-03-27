## Website Hosting:
   **Server**: Rackspace
	We experimented with various means to host the website’s flask script on Rackspace. Initially, we followed the guide provided on class forum Piazza: 

https://github.com/keerthanakumar/cs373-imdb/wiki/uWSGI-and-nginx-setup
      
This seeks to host Python Framerwork [Flask](http://flask.pocoo.org/) using [nginx](http://nginx.org/en/) and [uWSGI](https://uwsgi-docs.readthedocs.org/en/latest/). 

Unfortunately, playing around with the wiki and some other guides online, we weren’t able to find the set of configuration settings that would allow connections that didn’t time out. 
	
Eventually, we turned to running the server locally through “screen”, then detaching from the process so that the job persists, so that the flask server is running even when we disconnect our connection through SSH. The server runs on localhost, but it set to accept external connections.

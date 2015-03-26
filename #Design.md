
##RESTful API

The Elementalists' Periodic Table API seeks to provide information about standard periodic table elements, groups, and periods on the fly.We created a Restful API documentation, using online tool Apiary which provided a convenient way to mock up a RESTful API.Using the in-site API Blueprint Editor, a mock up can be generated, documented, and shared with team members.
Resulting API is expected to have the following calls:

* GET /api/element
    * Lists all the elements in the periodic table database

* GET /api/element/element_id
    * where element_id =Numeric id of the element representing atomic number.  
    * Returns a single element with all of its properties and details.

* GET /api/period
    * Lists all the periods in the periodic table database

* GET /api/period/period_id
    * where period_id = period number of the period in the periodic table (ranging from 1 - 8) 
    * Returns an individual period with its’ respective details. 

* GET /api/group/
    * Lists all the groups in the periodic table database 

* GET /api/group/group_id
    * where group_id = Group number of the group in the periodic table (ranging from 1 -18)
    * Returns an individual group with its’ group properties and details.

*GET /api/trivia
    * Lists all trivia in the periodic table database

*GET /api/trivia/trivia_id
    * where trivia_id = trivia number in the periodic table database
    * Returns an individual trivia about periodic table components.
##Flask

###Front- end:
* _Technologies:_

    Twitter Bootstrap CSS framework.  Bootstrap gives responsiveness to the page design, allowing it to scale properly on various screen sizes.  It provides a variety of helpful assets used in the project including a navigation bar, billboards for many pages, a carousel image viewer on the home-page, and layout aid using Bootstrap’s scaffolding classes.

* _HTML & CSS_

* _Jinja2 Template Engine_

    Jinja2 Template Engine - a templating tool integrated into Flask to aid in uniformity between layouts and design.  It allows populating template pages with information or using inheritance between template pages to create a diversity of pages with uniform design.

###Routing:
Flask manages the routing for the website.  Currently the structure is as follows:
* /   	- home page, index
    * Calls index() function
* /about 	- group age, info on team members:
    * Calls about() function
* /group/<name>	- based on the name provided, yields a page describing the group.
   * Calls group(name=none) function.  If name is absent or incorrect, a “Page not found” error is displayed.
* /period/<#>	- based on the period number, yields a page describing that period.
    * Calls period(name=none) function.  If name is absent or incorrect, a “Page not found” error is displayed.
* /element/<name>- based on the element name provided, yields that element’s page.
    * calls element(name=none) function.  If name is absent or incorrect, a “Page not found” error is display
* Each function call returns the correct flask template page using the render_template function.
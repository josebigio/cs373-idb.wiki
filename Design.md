
##RESTful API

The Elementalists' Periodic Table API seeks to provide information about standard periodic table elements, groups, and periods on the fly.  We created a Restful API documentation, using online tool Apiary which provided a convenient way to mock up a RESTful API.  Using the in-site API Blueprint Editor, a mock up can be generated, documented, and shared with team members.

Resulting API is expected to have the following calls:

* **GET** /api/element
    * Lists all the elements in the periodic table database

* **GET** /api/element/element_id
    * where element_id =Numeric id of the element representing atomic number.  
    * Returns a single element with all of its properties and details.

* **GET** /api/period
    * Lists all the periods in the periodic table database

* **GET** /api/period/period_id
    * where period_id = period number of the period in the periodic table (ranging from 1 - 8) 
    * Returns an individual period with its’ respective details. 

* **GET** /api/group/
    * Lists all the groups in the periodic table database 

* **GET** /api/group/group_id
    * where group_id = Group number of the group in the periodic table (ranging from 1 -18)
    * Returns an individual group with its’ group properties and details.

* **GET** /api/trivia
    * Lists all trivia in the periodic table database

* **GET** /api/trivia/trivia_id
    * where trivia_id = trivia number in the periodic table database
    * Returns an individual trivia about periodic table components.

##Flask

As seen in our UML diagram, our database will have **four** main entities: groups, periods,elements and trivia. 

![Our UML Design](https://github.com/josebigio/cs373-idb/blob/master/Technical%20Report%20Images/first_draft_uml.jpg)

[Models.py](https://github.com/josebigio/cs373-idb/blob/master/app/models.py) has the source code to represent these entities and they are organized in a typical object oriented manner. Every entity is a class that inherits from the db.Model base class provided by the _SQLAlchelmy/Flask framework_. To represent relationships, the db object provides us with the relationship method and a column variable to represent columns. It is important to mention that the flask models do not require any SQL terminology as the framework will take care of translating our object oriented like syntax into proper queries.

Elements will use their atomic number as the primary key and will have two foreign keys: a number that denotes its group membership and a second number that correlates to the period. Additionally, it will hold a one to many relationship to our Trivia class. This way any element, such as Hydrogen, can have multiple trivia classes relating to its group, period, and its individual characteristics. The remaining columns only store data: symbol, name, atomic mass and history.

Periods use their row as the primary key. Because every row is unique, we are not required to assign a surrogate key, cutting down on the overhead of the class. Unlike the element class, Period has an __init_ method_ that allows it to have an optional description and property. When drawn, it's representation will simply be a row. The period class has two relationships created using the db.relationship method provided by the framework: a multiplicity of elements that claim membership to the row and the . This way for example, Period 1 should store Helium and Hydrogen and trivias like historical information about it. The other data columns it will has are description and properties.

Groups are very similar to periods, grouping a series of elements together based on similar chemical characteristics. Every group has its column as its primary key and just like periods, has a one to many relationship to the Trivia class for the same reasons. Since groups have names like "Alkali" and "Noble Gas", its _init_ method takes one additional parameter to store the group name. Its representation while be a single numerical value, which will serve as the group's primary key.

Lastly, the Trivia class represents an interesting aspect of a particular element, group or period.  Entries in this Entity will take the form, "Did you know that Hydrogen is forged in the stars?", and other similar interesting factoids.  Each independent trivia element will have an id number as its primary key which, is automatically computed by the system framework. Each trivia item contains three foreign keys; one for elements, periods and groups each. Only one of these numbers holds a real value relating to entity with which it is associated. For example, if we are discussing a trivia item related to a group, its period_row and element_atomic_number will be null.

###Front- end:

####Technologies

* _Twitter Bootstrap CSS Framework_  
    * Bootstrap gives responsiveness to the page design, allowing it to scale properly on various screen sizes.  It provides a variety of helpful assets used in the project including a navigation bar, billboards for many pages, a carousel image viewer on the home-page, and layout aid using Bootstrap’s scaffolding classes.

* _HTML & CSS_
    * Current content is generated using static generated HTML.  Each unique set of entities references their own CSS file which dictates their page styling.

* _Jinja2 Template Engine_
    * A templating tool integrated into Flask to aid in uniformity between layouts and design.  It allows populating template pages with information or using inheritance between template pages to create a diversity of pages with uniform design.

###Splash Page
 
The interactive,dynamic periodic table on the home page was inspired from [Hugo Giraudel's periodic table project](http://cssdeck.com/labs/periodic-table/).

###Routing
Flask manages the routing for the website.  Currently the structure is as follows:
* **/**   	- home page, index
    * Calls index() function
* **/about** 	- group age, info on team members:
    * Calls about() function
* **/group/<name>**    - based on the name provided, yields a page describing the group.
   * Calls group(name=none) function.  If name is absent or incorrect, a “Page not found” error is displayed.
* **/period/<#>**	- based on the period number, yields a page describing that period.
    * Calls period(name=none) function.  If name is absent or incorrect, a “Page not found” error is displayed.
* **/element/<name>**- based on the element name provided, yields that element’s page.
    * calls element(name=none) function.  If name is absent or incorrect, a “Page not found” error is display

Each function call returns the correct flask template page using the render_template function.
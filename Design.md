#Front- end:
* _Technologies:_

    Twitter Bootstrap CSS framework.  Bootstrap gives responsiveness to the page design, allowing it to scale properly on various screen sizes.  It provides a variety of helpful assets used in the project including a navigation bar, billboards for many pages, a carousel image viewer on the home-page, and layout aid using Bootstrap’s scaffolding classes.

* _HTML & CSS_

* _Jinja2 Template Engine_

    Jinja2 Template Engine - a templating tool integrated into Flask to aid in uniformity between layouts and design.  It allows populating template pages with information or using inheritance between template pages to create a diversity of pages with uniform design.


Jinja2 Template Engine - a templating tool integrated into Flask to aid in uniformity between layouts and design.  It allows populating template pages with information or using inheritance between template pages to create a diversity of pages with uniform design.

#Routing:
Flask manages the routing for the website.  Currently the structure is as follows:
/   	- home page, index
Calls index() function
/about 	- group age, info on team members:
Calls about() function
/group/<name>	- based on the name provided, yields a page describing the group.
calls group(name=none) function.  If name is absent or incorrect, a “Page not found” error is displayed.
/period/<#>	- based on the period number, yields a page describing that period.
calls period(name=none) function.  If name is absent or incorrect, a “Page not found” error is displayed.
/element/<name>- based on the element name provided, yields that element’s page.
calls element(name=none) function.  If name is absent or incorrect, a “Page not found” error is display

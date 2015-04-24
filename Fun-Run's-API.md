The foreign API we used was created by the team Flask me anything. Their project is called Fun Runs and the main idea behind it is an IDB-like database of special marathon's that are considered fun or eccentric and are taking place in the US.

A link to their Apiary can be found here: http://docs.funruns2k15.apiary.io/#  It mainly revolves around returning Fun Run JASON objects which contain information like a link to their website, the address of the run, the number of miles, etc. 

As a group we concluded that due to the distinct nature of both our projects, there was no way of synergizing them together. As such we decided to do something completely isolated from our project. We created a new page called funRun (http://www.theperiodictableproject.me/funRun) that displays a map of the US with markers to every Fun Run.

To do so, we used the api call http://104.239.139.43:8000/api/funruns which returns a JASON object of all the Fun Run's in their database. We then iterated across it to retrieve the URL of every mini google-map they embed in each Fun Runs page. Embedded within this URL is the latitude and location of the race which we saved. As we iterated, we also saved the name of the Fun Run and a URL to its main site. With this 4 parameters (latitude,longitude,name of run,website of run) we where able to use google map's API to embedd the mentioned map into our site.

The relevant code for obtaining this parameters is shown below:

`
	@app.route('/funRun')
	 def funRunApi():

	    response = urllib2.urlopen('http://104.239.139.43:8000/api/funruns')
	    data = json.load(response)
	    fun_run_arr = data.get('funruns')
	    result = []
	    for fun_run in fun_run_arr:
	        lat, lon = getLatLonFromMapUrl(fun_run['map_url'])
	        result.append([lat, lon, fun_run['name'].encode('ascii','ignore'), fun_run['website'].encode('ascii','ignore')])
	    return render_template("funRunApi.html", funRunArr=result)

`
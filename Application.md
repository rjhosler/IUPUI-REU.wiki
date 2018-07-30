#### emergencies() 
* Handles GET request through flask. URL string parameters are start time, interval count, and time interval (15 minute default)
* Returns the predicted intensities in a 100 by 100 grid for each specified interval.
#### assignments() 
* Handles the POST request through flask and uses the passed in json file of truck locations.
* Returns the new truck locations based on Wasserstein barycenter calculations.
#### SingleProcessUpdate()
* Handles GET request through flask. URL string parameters are xcoord (longitude), ycoord (latitude) and datetime string ('%Y-%m-%d %H:%M:%S'). 
* Example URL: "http://127.0.0.1:5000/SingleProcessUpdate?xcoord=-86.351&ycoord=39.152&datetime=2017-12-28 04:48:53".
* Calls update function in point process and returns confirmation message.
#### ProcessUpdate()
* Form request with login.html allows for CSV upload of data with column names 'XCOORD', 'YCOORD' and 'DATE_TIME' referring to longitude, latitude and datetime string '%Y-%m-%d %H:%M:%S' respectively.
* Calls update function in point process and returns confirmation message.
#### filter_data (data)
##### data
> * data: truck data from the post request
* Converts the json truck data into a numpy array and returns it
#### wasserstein_cluster (Param list)
##### Param list:
> * trucks: the initial truck locations in latitude and longitude coordinates.
> * interval_time: duration of each interval
> * interval_count: amount of predicted intensities to sum and cluster over
> * start_time: initial time before intervals
* Processes and clusters the data and returns the new truck locations.
#### shrink_data (trucks)
##### trucks
> * trucks: latitude and longitude location of the trucks
* Filter out the trucks that cannot be moved.
#### close_assignment (Param list)
##### Param list:
> * centers: the current centers post cluster calculations
> * trucks: the current location of movable trucks
* Re-orders the centers to have every truck move to the closest center. This will minimize the drive time necessary for each truck after assignment.
* Return the ordered centers

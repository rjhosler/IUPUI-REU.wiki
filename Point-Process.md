### Class: PointProcessTrain(Init param list)
##### Init param list:
> * training_points: Pandas dataframe with  format of DATE_TIME: datetime string,'%Y-%m-%d %H:%M:%S', XCOORD: longitude coordinate, YCOORD: latitude coordinate
> * xgridsize: size of grid in x direction
> * ygridsize: size of grid in y direction
> * ysize: Size of grid in y direction
> * xmin: Smallest longitude coordinate in data set
> * xmax: Largest latitude coordinate in data set
> * ymin: Smallest latitude coordinate in data set
> * ymax: Largest latitude coordinate in data set
> * w: List of omega values to use in fixed basis of Hawkes process exponential triggering kernels
> * pred_interval_label: ‘hours’, ‘15minutes’, ‘minutes’. Determines the subdivision of future event predictions. ‘15minutes’ will allow the process to predict new intensity values every 15 minutes
track_granularity: Number of training iterations between saving out model parameters for debugging purposes. (Does not affect the training process) 
> * lam_memory: Number of Lambda (intensity) values to save out to examine model performance before running predictions
> * final_param_save_loc: Path to and name of .npz file where model parameters will be stored
> * param_track_save_loc: Path to and name of .npz file where model parameters at various points in the training process will be saved for debugging purposes
#### coord_to_grid (Param list)
##### Param list
> * xcoord: longitude
> * ycoord: latitude
* Convert the latitude and longitude coordinate to a grid location
#### grid_to_coord (Param list)
##### Param list
> * xbin: x coordinate in the grid
> * ybin: y coordinate in the grid
* Convert the grid location to a latitude and longitude coordinate
#### get_hour_vec_indx (event_time)
##### event time
> * event time: time stamp
* Returns the hour vector index. Note that hour vector may not have length of 24.
#### global_update (Param list)
##### Param list:
>   * event_time: current time
>   * last_event_time: previous time
>   * day_prob: the day probability vector
>   * hour_prob: the hour probability vector 
* Update the periodic trends and the triggering function F over the time since the last event. F is updated over entire array. Returns last event time, day probability vector, hour probability vector, and triggering function F

#### local_update (Param list)
##### Param list:
> * Gtimes: time of when an event last occurred at this grid cell.  
> * event_time: time of current event
> * day_prob: day probability vector
> * hour_prob: hour probability vector
> * F: triggering function
> * mu: background rate
> * theta: Hawkes process virality. 
> * gx: x coordinate of grid cell
> * gy: y coordinate of grid cell
* Update the local intensity at the grid cell level. Returns the triggering function F, background rate mu, and Gtimes. 
#### get_intensity(Param list)
##### Param list:
> * mu: background rate. Can be entire array or specific index
> * F: triggering kernel. Can be entire array or specific index
> * hour_prob: hour probability. Can be entire array or specific index
> * day_prob: day probability. Can be entire array or specific index
* Returns updated value(s) of lambda. If all inputs are arrays, returns updated intensities for entire grid. If all inputs are values at a specific index, returns updated intensity at that specific index.
#### train(progress_bar)
##### progress_bar
> * progress_bar: boolean value. when set to true, will periodically print the percentage of completion 
* Trains model over inputted training data. Saves out model parameters every track_granularity iterations. Calculates values of Lambda over final lam_memory points in the training process for debugging purposes.
#### save_params(save_tracked_params)
##### save_tracked_params
> * save_tracked_params: when set to true, will save out the tracked parameters
* Saves final trained model parameters and (if specified) values of parameters over the course of the training process
#### param_examine()
* Displays Hawkes process theta values over training process as well as hour and day vectors for evaluating choice of their learning rate
#### model_hotspot_examine(Param list)
##### Param list
> * num_points: number of intensity arrays to sum ove
> * num_hotspots: number of hotspots to compare
* Displays top model and real hotspots. Use for checking that trained Hawkes process produces values in appropriate grid cells with appropriate orders of magnitude
### Class: PointProcessRun(Init param list)
##### Init param list
> * param_location: path to and name of .npz file with trained parameter values
> *  save_loc: path to and name of .npz file where updated parameters should be saved. If None, param_location will be overwritten.
#### update_from_new_inputs (Param list)
##### Param list
> * update_csv: path to and name of .csv file with spatial-temporal data to update model with. Format of DATE_TIME: datetime string,'%Y-%m-%d %H:%M:%S', XCOORD: longitude coordinate, YCOORD: latitude coordinate
* Updates model parameters based on new .csv data
#### calculate_future_intensity (Param list)
##### Param list
> * future_time: Datetimes of time in future for which intensity values should be calculated
> * decay: bool to specify if triggering functions should be decayed
* Returns array of predicted lambda values at each grid location for specified future_time
#### get_future_events (Param list)
##### Param list
> * start_time: Datetime of prediction starting time
> * num_periods: number of future predictions to generate
> * top_percent: intensity values in this percentile or higher are returned
* Calculates num_periods intensity values in increments of pred_interval_label. Returns intensity array of size [num_periods, xgridsize, ygridsize], array of Datetimes of size [num_periods] corresponding to intensity predictions and time in seconds between each intensity calculation
#### get_events_for_api (Param list)
##### Param list
> * start_time: Datetime of prediction starting time
> * num_periods: number of future predictions to generate
> * top_percent: intensity values in this percentile or higher are returned
* Returns array of intensities with format [[lat, long, intensity] [lat, long, intensity]...], array of Datetimes of size [num_periods] corresponding to intensity predictions and time in seconds between each intensity calculation
#### get_time_increment ()
* Returns time in seconds between each projected intensity predictions
#### test_projection (Param list)
##### Param list
> * test_points: Pandas dataframe of process points not used for training
> * num_hotspots: number of hotspots to compare
> * top_percent: intensity values in this percentile or higher are used for calculation
* Displays top predicted and real hotspots. 
* Returns intensity prediction arrays, array of times at which intensities were predicted, array with number of predicted events in each cell, the locations of num_hotspots predicted hotspots in descending order, the total number of real events in each cell, the locations of num_hotspots real hotspots in descending order, the predictive accuracy index
#### predictive_accuracy (Param list)
##### Param list:
> * tot_pred: 2D array of number of predicted events in each grid cell
> * pred_locs: Indices of grid cells with largest amount of predicted events
> * tot_events: 2D array of number of real events in each grid cell
* Returns the predictive accuracy index for given values, defined as hit_num/area_fraction
#### locs_for_wasserstein (Param list)
##### Param list
> * start_time: Datetime of prediction starting time
> * num_periods: number of future predictions to generate
> * top_percent: intensity values in this percentile or higher are returned
* Returns summed intensity values in form of array( [[lat, long, intensity] [lat, long, intensity]...]) for use by 
#### reshape_lam (Param list)
##### Param list
> * lam: 2D matrix of intensity values
> * list_format: ‘np’ or None
* Reshapes 2D intensity array into form of  [[lat, long, intensity] [lat, long, intensity]...]. If list_format != ‘np’, a list is returned. If list_format == ‘np’, a numpy array is returned

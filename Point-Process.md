### Class: PointProcessTrain(Init param list)
##### Init param list:
> * training_points: Pandas dataframe with  format of DATE_TIME: datetime string,'%Y-%m-%d %H:%M:%S' OR Unix timestamps, XCOORD: longitude coordinate, YCOORD: latitude coordinate
> * xgridsize: size of grid in x direction
> * ygridsize: size of grid in y direction
> * ysize: Size of grid in y direction
> * xmin: Smallest longitude coordinate in data set
> * xmax: Largest latitude coordinate in data set
> * ymin: Smallest latitude coordinate in data set
> * ymax: Largest latitude coordinate in data set
> * w: List of omega values to use in fixed basis of Hawkes process exponential triggering kernels
> * pred_interval_label: ‘hours’, ‘15minutes’, ‘minutes’. Determines the subdivision of future event predictions. ‘15minutes’ will allow the process to predict new intensity values every 15 minutes
> * track_granularity: Number of training iterations between saving out model parameters for debugging purposes. (Does not affect the training process) 
> * lam_memory: Number of Lambda (intensity) values to save out to examine model performance before running predictions
> * final_param_save_loc: Path to and name of .npz file where model parameters will be stored
> * param_track_save_loc: Path to and name of .npz file where model parameters at various points in the training process will be saved for debugging purposes
* NOTE on dimensional analysis: This class is initialized so that model parameters are calculated with 1 unit of time = 1 day. This means that the Hawkes process intensities have unit of # events/day. When projecting into the future, intensities are weighted by a probability vector with length set by pred_interval_label (a pred_interval_label of '15 minutes' results in a probability vector with length 96). A time unit of 1 day may not be appropriate for all data sets and may need to be altered. If these alterations are made, the pred_interval_weighting should be adjusted accordingly.  
#### coord_to_grid (Param list)
##### Param list
> * xcoord: longitude
> * ycoord: latitude
* Convert the latitude and longitude coordinate to a grid location
#### grid_to_coord (Param list)
##### Param list
> * xbin: x coordinate in the grid
> * ybin: y coordinate in the grid
* Convert the grid location to a longitude and latitude coordinate
#### get_hour_vec_indx (event_time)
##### event time
> * event time: time stamp
* Returns the hour vector index. Note that hour vector may not have length of 24
#### global_update (Param list)
##### Param list:
>   * event_time: current time
>   * last_event_time: previous time
>   * day_prob: the day probability vector
>   * hour_prob: the hour probability vector 
>   * F: triggering function
* Update the periodic trends and the triggering function F over the time since the last event. F is updated over entire array. Returns last event time, day probability vector, hour probability vector, and triggering function F
* NOTE: the learning rates dt_day and dt_hour may not be appropriate to all data sets and can be adjusted.

#### local_update (Param list)
##### Param list:
> * Gtimes: dataframe of times where event last occurred in grid cells  
> * event_time: time of current event
> * day_prob: day probability vector
> * hour_prob: hour probability vector
> * F: triggering function
> * mu: background rate
> * theta: Hawkes process virility 
> * gx: x coordinate of grid cell
> * gy: y coordinate of grid cell
* Update the local intensity at the grid cell level. Returns the triggering function F, background rate mu, and Gtimes
* NOTE: mu initialization may not be set to correct value and can be altered. Also, learning rate dt may need to be adjusted 
#### get_intensity(Param list)
##### Param list:
> * mu: background rate. Can be entire array or specific index
> * F: triggering kernel. Can be entire array or specific index
> * hour_prob: hour probability. Can be entire array or specific index
> * day_prob: day probability. Can be entire array or specific index
> * time_weighted:  boolean value. False when calculating for model update. True when calculating for predictions
* Returns updated value(s) of lambda. If all inputs are arrays, returns updated intensities for entire grid. If all inputs are values at a specific index, returns updated intensity at that specific index
#### train(progress_bar)
##### progress_bar
> * progress_bar: boolean value. When set to true, will periodically print the percentage of completion 
* Trains model over inputted training data. Saves out model parameters every track_granularity iterations. Calculates values of Lambda over final lam_memory points in the training process for debugging purposes
#### save_params(save_tracked_params)
##### save_tracked_params
> * save_tracked_params: boolean value. When set to true, will save out the tracked parameters
* Saves final trained model parameters and (if specified) values of parameters over the course of the training process
#### param_examine()
* Suggests parameters to examine for evaluating model convergence and learning rates. (May indicate need for different initial conditions)
#### model_hotspot_examine(Param list)
##### Param list
> * num_points: number of intensity arrays to sum over
> * num_hotspots: number of hotspots to compare
* Displays top model and real hotspots. Use for checking that trained Hawkes process produces values in appropriate grid cells with appropriate orders of magnitude
### Class: PointProcessRun(Init param list)
##### Init param list
> * param_location: path to and name of .npz file with trained parameter values
> *  save_loc: path to and name of .npz file where updated parameters should be saved. If None, param_location will be overwritten with new values when process is updated
#### update_from_new_inputs (Param list)
##### Param list
> * update_data: data frame with spatial-temporal data to update model with. Format of DATE_TIME: datetime string,'%Y-%m-%d %H:%M:%S' OR unix timestamp, XCOORD: longitude coordinate, YCOORD: latitude coordinate
> * save_out: boolean value. When set to true will save updated model parameters to save_loc.npz
* Updates model parameters based on new data
#### calculate_future_intensity (Param list)
##### Param list
> * future_time: Datetime of time in future for which intensity values should be calculated
> * decay: boolean value. Specifies if triggering functions should be decayed. Recommended to set false if not using synthetic Hawkes process
* Returns array of predicted lambda values at each grid location for specified future_time
#### get_future_events (Param list)
##### Param list
> * start_time: Datetime of prediction starting time
> * num_periods: number of future predictions to generate
> * time_step: time between each future prediction specified in MINUTES
> * top_percent: intensity values in this percentile or higher are returned
* Calculates num_periods intensity values in increments of pred_interval_label. Returns intensity array of size [num_periods, xgridsize, ygridsize], array of Datetimes of size [num_periods] corresponding to intensity predictions and time in seconds between each intensity calculation
#### get_future_events_with_synthetic (Param list)
##### Param list
> * start_time: Datetime of prediction starting time
> * num_periods: number of future predictions to generate
> * time_step: time between each future prediction specified in MINUTES
> * top_percent: intensity values in this percentile or higher are returned
> * num_iterations: number of synthetic processes to generate and average over
* Calculates num_periods intensity values in increments of pred_interval_label. Uses a synthetic Hawkes process to re-trigger individual grid cells. Intensity is an average of num_iterations calculations. Returns intensity array of size [num_periods, xgridsize, ygridsize], array of Datetimes of size [num_periods] corresponding to intensity predictions and time in seconds between each intensity calculation
#### get_events_for_api (Param list)
##### Param list
> * start_time: Datetime of prediction starting time
> * num_periods: number of future predictions to generate
> * time_step: time between each future prediction specified in MINUTES
> * top_percent: intensity values in this percentile or higher are returned
> * use_synthetic: boolean value. If true, will call get_future_events_with_synthetic. If false, will call get_future_events
* Returns array of intensities with format [[lat, long, intensity] [lat, long, intensity]...], array of Datetimes of size [num_periods] corresponding to intensity predictions and time in seconds between each intensity calculation
#### get_time_increment (Param list)
##### Param list
> * time_step: time between each future prediction specified in MINUTES
* Returns time in seconds between each projected intensity predictions and scaling factor to multiply by intensity predictions if projection time step is different from the one expected by the model
#### test_projection (Param list)
##### Param list
> * test_points: Pandas dataframe of process points not used for training
> * num_hotspots: number of hotspots to compare
> * top_percent: intensity values in this percentile or higher are used for calculation
> * time_step: time between each future prediction specified in MINUTES
> * use_synthetic: boolean value. If true, will call get_future_events_with_synthetic. If false, will call get_future_events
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
> * time_step: time between each future prediction specified in MINUTES
> * use_synthetic: boolean value. If true, will call get_future_events_with_synthetic. If false, will call get_future_events
* Returns summed intensity values in form of array( [[lat, long, intensity] [lat, long, intensity]...]) for use by 
#### reshape_lam (Param list)
##### Param list
> * lam: 2D matrix of intensity values
> * list_format: ‘np’ or None
* Reshapes 2D intensity array into form of  [[lat, long, intensity] [lat, long, intensity]...]. If list_format != ‘np’, a list is returned. If list_format == ‘np’, a numpy array is returned
#### ESTProecss(Param list)
##### Param list
> * mu: background rate matrix
> * theta: Hawkes process virility values
> * w: Hawkes process omega values
> * T: total time over which to project future events
* Returns array of events for a synthetic Hawkes process

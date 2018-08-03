### Class: Cluster (Init param list)
##### Init param list
> * n: number of clusters
> *  data: data to cluster over in the format of [xcoord, ycoord, intensity]
#### wasserstein (lam)
##### lam
> * lam: smoothing parameter
* Computes Wasserstein Barycenters while converging on the smooth primal (T*). Large lam values and data can cause slow computation and numeric overflow
#### kmeans_cluster (init)
##### init
> * init: initialize centers to current centers or random centers
* Uses the sklearn kmeans algorithm to compute centers
#### cluster_assignment() 
* Assigns point to the closest (euclidean distance) centers
#### remove_points (still_data)
##### still_data
> * still_data: locations of trucks that cannot move
* Removes points that are closest to immovable trucks. We do not want to assign trucks to medical events that are already covered.
#### calc_avg_dist() 
* Computes the within-cluster average euclidean distance weighted by point intensities
#### round_off() 
* After wasserstein computation, move the centers to the mean coordinates of their respective clusters. Equivalent to the update parameter step of the kmeans algorithm
#### set_centers (Param list)
##### Param list
> * centers: coordinates
> * n: number of centers to use
* Set the current centers to the passed centers. Randomly choose n of them. (this is without replacement, so set n to the length of ‘centers’ if you want to use all of them
#### randomize_centers()
* Sets centers to randomly chosen points in the data.
#### learn_lam (Param list)
##### Param list
> * n_iter: number of iterations
> * rand_centers: randomize centers after each iteration
> * lam: Initial smoothing parameter. It is recommended to set this number near the length of the intensity data
* Uses the wasserstein method while heuristically learning optimal smoothing parameters. Sets centers after computations and returns the lam value
#### driving_distance (Param list)
> * coord1: latitude and longitude coordinate
> * coord2: latitude and longitude coordinate
* Query the google api to calculate and return the driving distance (in kilometers) between the two coordinates.
#### process_data_kmeans() 
* Driver method to use the kmeans algorithm
#### get_dist()  
* Return the average within cluster euclidean distance weighted by point intensities 
#### get_data()
* Return the data that was clustered over
#### get_centers()
* Return the current centers

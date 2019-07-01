### Arguments to Nmmso class

The `Nmmso` class has one required arguments and four optional arguments:

* `problem` (required): the instance of the class defining the problem to optimise.  The class must implement the `fitness` and `get_bounds` methods.
* `swarm_size` (optional, default = 4 + floor(3*log(D)), where D is the number of dimensions of the problem): the maximum number of particles in a swarm. 
* `max_evol` (optional, default = 100): maximum number of swarms that are updated in each iteration.
* `tol_val` (optional, default = 1e-06): tolerance of Euclidean distance between swarms. Swarms whose distance is below this threshold will be merged.
* `fitness_caller` : used to specify parallelism, see below.

### Methods of Nmmso class

The `Nmmso` class has three user-facing methods:

* `run( number_of_fitness_evaluations )` : runs the optimisation algorithm and stops at the end of the iteration when the number of evaluations of the fitness function has exceeded the given limit.  Returns a list of `ModeResult` objects that have attributes for the `location` and `value` of each mode.
* `iterate()` : runs a single iteration of the algorithm.
* `get_result()` :   Returns a list of `ModeResult` objects that have attributes for the `location` and `value` of each mode. This is the same result data structure that is returned by the `run` method and is provided so that the same result object can be used when the algorithm is run using the `iterate` method rather than the `run` method. 
* `add_listener( listener )` : adds a listener object that is called at various points in the algorithm.  Listener objects are described later in this documentation.

### Attributes of the `Nmmso` and `Swarm` classes

While the results return by the `run` methods are enough when users are only interested in the modes that have been discovered, the `Nmmso` class contains other attributes which contain information regarding the state of the algorithm. The `Nmmso` class contains an instance of the `Swarm` class each active swarm.  The `Swarm` class also contains many useful attributes for anyone wishing to track the performance of the algorithm.

Attributes of `Nmmso` class:

* `evaluations` : number of evaluations of the fitness function that have been performed so far
* `swarms` : a `Set` of `Swarm` objects, one for each active swarm.

Attributes of the `Swarm` class:

* `id` : a unique identification number of this swarm.
* `mode_location` : the location of this mode (1D Numpy array of parameter values).
* `mode_value` : the fitness of the mode location.
* `number_of_particles`: number of particles in the swarm.
* `history_locations` : 2D Numpy array containing the current locations of each particle in the swarm. 
* `history_values` : 1D Numpy array containing the fitness values for current locations of each particle in the swarm.
* `velocities` : 2D Numpy array containing current velocity of each particle in the swarm.
* `pbest_location` : 2D Numpy array containing the best location discovered for each particle.
* `pbest_value` : 1D Numpy array containing the fitness value associated with the best location for each particle in the swarm.
 
Note that all the arrays that contain data for each particle are initialised with zeros for all 
parameter values and `-Inf` for all fitness values. These values will be populated with actual
data as each particle is added.
## Using pynmmso

We will demonstrate using NMMSO to solve a one-dimensional optimisation problem. The function will we optimise is:

-x^4 + x^3 + 3x^2

Plotting this function with x in the range [-2, 3] gives:

[[images/1D-function.png]]

This function has two optima (one global and one local).  We can use NMMSO to find these optima.

First we need to write Python code that captures the problem we wish to solve. Problems must be written as a Python class that implements two functions: `fitness` and `get_bounds`.

The `fitness` function takes one argument. This argument is a 1D Numpy array containing a value for each parameter of the problem.  Since our problem is one dimensional this array will contain a single value. The function must return a single scalar value which is the *fitness* for the given parameter values.  This is where we implement the function to be optimised.

The ```get_bounds``` function takes no arguments and returns two Python lists that define the bounds of the parameter search.  The first list specifies the minimum value for each parameter, the second list specifies the maximum value for each parameter.  As our problem is one dimensional there will only be one value in each list.

The implementation of our problem in Python is therefore:

```
class MyProblem:
    @staticmethod
    def fitness(params):
        x = params[0]
        return -x**4 + x**3 + 3 * x**2

    @staticmethod
    def get_bounds():
        return [-2], [3]
```

The following code uses NMMSO to solve this problem. The `Nmmso` object is constructed 
with an instance of the problem class. The algorithm is then run and will stop at the 
end of the iteration where the number of fitness function evaluations exceeds the given 
amount. When run the algorithm returns a list of objects that contain the location and 
value for each of the discovered modes.


```
from pynmmso import Nmmso


class MyProblem:
    @staticmethod
    def fitness(params):
        x = params[0]
        return -x**4 + x**3 + 3 * x**2

    @staticmethod
    def get_bounds():
        return [-2], [3]


def main():
    number_of_fitness_evaluations = 1000

    nmmso = Nmmso(MyProblem())
    my_result = nmmso.run(number_of_fitness_evaluations)
    for mode_result in my_result:
        print("Mode at {} has value {}".format(mode_result.location, mode_result.value))


if __name__ == "__main__":
    main()
```

Running this code produces output similar to the following:

```
Mode at [1.65586203] has value 5.247909824656198
Mode at [-0.90586887] has value 1.0450589249496887
```

The algorithm has successfully found the two optima of this problem.

## A two-dimensional example

To demonstrate a two dimensional example we will use the following function which is the same function as our 1D example but applied to both parameters and the result added together:

-x^4 + x^3 + 3x^2 - y^4 + y^3 + 3y^2

This functions looks like:

[[images/2D-function.png]]

This function as four optima (one global and three local).

Our problem class is very similar but the `fitness` function now extracts two parameter values from the given
array and the `get_bounds` function includes an additional dimension on each of the lists it returns.

```
class My2DProblem:
    @staticmethod
    def fitness(params):
        x = params[0]
        y = params[1]
        return -x**4 + x**3 + 3 * x**2 -y**4 + y**3 + 3 * y**2

    @staticmethod
    def get_bounds():
        return [-2, -2], [3, 3]

```

The rest of the code is identical to the 1D case except we now pass `Nmmso` an instance of this the `My2DProblem` class and we have increased the number of allowed evaluations of the fitness function as this is a more complex problem.

```
from pynmmso import Nmmso


class My2DProblem:
    @staticmethod
    def fitness(params):
        x = params[0]
        y = params[1]
        return -x**4 + x**3 + 3 * x**2 -y**4 + y**3 + 3 * y**2

    @staticmethod
    def get_bounds():
        return [-2, -2], [3, 3]


def main():
    number_of_fitness_evaluations = 5000
    nmmso = Nmmso(My2DProblem())
    my_result = nmmso.run(number_of_fitness_evaluations)
    for mode_result in my_result:
        print("Mode at {} has value {}".format(mode_result.location, mode_result.value))


if __name__ == "__main__":
    main()
```

This produces output like:

```
Mode at [-0.90587247 -0.90586955] has value 2.0901178498359814
Mode at [-0.90587247  1.65586884] has value 6.292968749938909
Mode at [ 1.65586884 -0.90586955] has value 6.292968749997689
Mode at [1.65586884 1.65586884] has value 10.495819650100618
```

The algorithm can be used for n-dimensional problems in the same way. 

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





## Using NMMSO on SBML models with libRoadRunner

This example shows how to use `Nmmso` to optimise parameters of a
systems biology model so that the when the model is simulated the
output fits close to experimental data. 

The model is available in SBML (Systems Biology Markup Language) from
the BioModels database (https://www.ebi.ac.uk/biomodels/). We will use
model `Leloup1999_CircadianRhythms_Neurospora` (https://www.ebi.ac.uk/biomodels/BIOMD0000000299).

This model has 10 parameters and simulates the concentration of three compounds over time. These
compounds are labelled M, FC and FN (respectively *frq* mRNA, cytosolic FRQ and nuclear FRQ). Running
the model with the default parameters to simulate 96 hours produces the following results:

[[images/sbml_simulation.png]]

To execute the simulations we will use the Python bindings for libRoadRunner (http://libroadrunner.org/).
libRoadRunner is a high performance and portable simulation engine for systems and synthetic biology
and can simulate models in SBML format.  Before running this example you must install libRoadRunner using `pip` as described at http://libroadrunner.org/install/

In our example we will first simulate the model with the default parameters to 
produce some fake experiment data. This model can take a while to reach the
repeating pattern of interest so we will only use the data from hours 48 to
96 as our fake experiment data.  The following code shows how this is done:

```
import roadrunner
import numpy as np
import urllib.request
from pynmmso import Nmmso

# Obtain SBML model from Biomodels and populate Road Runner
model = urllib.request.urlopen('http://www.ebi.ac.uk/biomodels-main/download?mid=BIOMD0000000299')
sbml = model.read().decode('utf-8')
rr = roadrunner.RoadRunner(sbml)

# Run the simulation and produce some fake experiment data.  If you have
# actual experiment data you will not need to run this simulation.
rr.resetToOrigin()
rr.timeCourseSelections = ['time', 'M', 'FC', 'FN']
fake_experiment_data = rr.simulate(0, 96, 97)

# Reduce the experiment data to be the data from 48 hours
# onwards when limit cycle has been reached and remove the
# time from the experiment data
fake_experiment_data = np.array(fake_experiment_data[48:, 1:])
```

Now we must define our problem class so that it takes an SBML model
and experiment data and then whenever a fitness function is to be
evaluated it simulates the model with the given parameter values,
compares the results to the experiment data and returns the score.

The following implementation of a problem class achieves this:

```
class SbmlModelProblem:
    def __init__(self, sbml, experimentData):
        self.sbml = sbml
        self.experimentData = experimentData
        self.rr = roadrunner.RoadRunner(self.sbml)

    def fitness(self, x):
        # Reset road runner for a new simulation
        self.rr.resetToOrigin()

        # Set the parameter values
        self.rr.vs = x[0]
        self.rr.vm = x[1]
        self.rr.Km = x[2]
        self.rr.KI = x[3]
        self.rr.n  = x[4]
        self.rr.ks = x[5]
        self.rr.vd = x[6]
        self.rr.Kd = x[7]
        self.rr.k1 = x[8]
        self.rr.k2 = x[9]

        # Run road runner
        self.rr.timeCourseSelections = ['time', 'M', 'FC', 'FN']
        result = self.rr.simulate(0, 96, 97)

        # Compare simulation result with experiment data for all three
        # species from hour 48 onwards
        sum_of_squares_error = np.sum(np.square(np.array(result[48:, 1:])-self.experimentData))

        # Nmmso finds the maximum so need to negate the sum of squares error
        return -sum_of_squares_error

    def get_bounds(self):
        #  +- 30% of the known original value
        original_values = np.array([1.6, 0.505, 0.5, 1, 4, 0.5, 1.4, 0.13, 0.5, 0.6])
        return 0.7 * original_values, 1.3 * original_values
```

Notice that the fitness value is based on the sum of the squares of the differences
between the experiment data and the simulated data. We actually return the negation
of this value because `Nmmso` looks for maxima and we wish to find the minima of the
sum of squared differences.

In this example the range of our search is from 70% of the original parameter
values to 130%.

When using `Nmmso` to find the optima of this problem we have wrapped the
problem class in the `UniformRangeProblem` as the range of the 5th parameter
is an order of magnitude larger than the range of some other parameters.

The whole code for this example is given below:

```
import roadrunner
import numpy as np
import urllib.request
from pynmmso import Nmmso
from pynmmso.listeners import TraceListener
from pynmmso.wrappers import UniformRangeProblem

class SbmlModelProblem:
    def __init__(self, sbml, experimentData):
        self.sbml = sbml
        self.experimentData = experimentData
        self.rr = None

    def fitness(self, x):
        if self.rr is None:
            self.rr = roadrunner.RoadRunner(self.sbml)

        # Reset road runner for a new simulation
        self.rr.resetToOrigin()

        # Set the parameter values
        self.rr.vs = x[0]
        self.rr.vm = x[1]
        self.rr.Km = x[2]
        self.rr.KI = x[3]
        self.rr.n  = x[4]
        self.rr.ks = x[5]
        self.rr.vd = x[6]
        self.rr.Kd = x[7]
        self.rr.k1 = x[8]
        self.rr.k2 = x[9]

        # Run road runner
        self.rr.timeCourseSelections = ['time', 'M', 'FC', 'FN']
        result = self.rr.simulate(0, 96, 97)

        # Compare simulation result with experiment data for all three
        # species from hour 48 onwards
        sum_of_squares_error = np.sum(np.square(np.array(result[48:, 1:])-self.experimentData))

        # Nmmso finds the maximum so need to negate the sum of squares error
        return -sum_of_squares_error

    def get_bounds(self):
        #  +- 30% of the known original value
        original_values = np.array([1.6, 0.505, 0.5, 1, 4, 0.5, 1.4, 0.13, 0.5, 0.6])
        return 0.7 * original_values, 1.3 * original_values

    def __getstate__(self):
        return {
          'sbml': self.sbml,
          'expData': self.experimentData
        }

    def __setstate__(self, state):
        self.sbml = state['sbml']
        self.experimentData = state['expData']
        # lazy init
        self.rr = None


def main():

    # Obtain SBML model from Biomodels and populate Road Runner
    model = urllib.request.urlopen('http://www.ebi.ac.uk/biomodels-main/download?mid=BIOMD0000000299')
    sbml = model.read().decode('utf-8')
    rr = roadrunner.RoadRunner(sbml)

    # Run the simulation and produce some fake experiment data.  If you have
    # actual experiment data you will not need to run this simulation.
    rr.resetToOrigin()
    rr.timeCourseSelections = ['time', 'M', 'FC', 'FN']
    fake_experiment_data = rr.simulate(0, 96, 97)

    # Reduce the experiment data to be the data from 48 hours
    # onwards when limit cycle has been reached and remove the
    # time from the experiment data
    fake_experiment_data = np.array(fake_experiment_data[48:, 1:])

    # Now run NMMSO to find the modes
    nmmso = Nmmso(UniformRangeProblem(SbmlModelProblem(sbml, fake_experiment_data)), 10)
    nmmso.add_listener(TraceListener(1))
    my_result = nmmso.run(50000)

    for mode_result in my_result:
        print("Mode at {} has value {}".format(mode_result.location, mode_result.value))


if __name__ == "__main__":
    main()
```

An example of the output produced is:

```
$ py -3 nmmso_sbml_no_pickle_example.py
Finished iteration 1, evaluations this iteration: 2, total evaluations: 2, number of swarms: 1
Finished iteration 2, evaluations this iteration: 3, total evaluations: 5, number of swarms: 1
Finished iteration 3, evaluations this iteration: 4, total evaluations: 9, number of swarms: 2
Finished iteration 4, evaluations this iteration: 4, total evaluations: 13, number of swarms: 1
Finished iteration 5, evaluations this iteration: 5, total evaluations: 18, number of swarms: 2
...
Finished iteration 4050, evaluations this iteration: 13, total evaluations: 49996, number of swarms: 8
Finished iteration 4051, evaluations this iteration: 11, total evaluations: 50007, number of swarms: 9
Maximum number of evaluations reached.  Total evaluations: 50007
Mode at [1.83300518 0.64292407 0.53266324 0.77911349 3.22643773 0.58176629
 1.50962613 0.09596992 0.56677789 0.74102608] has value -375.0896018420519
Mode at [1.69143306 0.50698701 0.44531905 0.92289411 3.28605287 0.5334762
 1.52721392 0.1498154  0.41813695 0.50371708] has value -0.9908861109815967
Mode at [1.4720693  0.43484405 0.35046449 1.00819481 2.97633838 0.53253388
 1.53027286 0.1151029  0.35690827 0.61169076] has value -1277.963711723522
Mode at [1.77193876 0.51404917 0.48122525 0.91334814 3.41401982 0.48369643
 1.32375064 0.10212665 0.58355957 0.70001479] has value -0.47645523999711026
Mode at [1.4720693  0.43484405 0.35046449 1.00819481 4.69534855 0.53253388
 1.53027286 0.15546245 0.51066278 0.61169076] has value -0.43359290704808984
Mode at [1.19176886 0.58090731 0.60777854 0.91381385 2.97633838 0.52783474
 1.62931756 0.1151029  0.35690827 0.70689591] has value -51.25010755423131
Mode at [1.2868676  0.61426983 0.40278255 1.00657115 4.99084017 0.57723478
 1.32578424 0.09815522 0.49821625 0.62239166] has value -398.6325975193052
Mode at [1.80746663 0.58381859 0.56064878 0.90437775 3.49700064 0.57345304
 1.45901078 0.10607889 0.41332519 0.73935558] has value -96.0916895041585
Mode at [1.63167241 0.52096666 0.54034485 0.91561329 4.73217941 0.47736178
 1.30451297 0.1025489  0.46427979 0.58791305] has value -1.3190290534862528
```

Note that the implementation of the `SbmlModelProblem` class above is a little more
complex because the `libRoadRunner` class cannot be pickled by Python so if we 
wish to use this implementation with multiprocessing we must delay the creation
of `libRoadRunner` object until the code is running on the worker.  This is why
the `libRoadRunner` object is created inside the `fitness` function rather than
the `__init__` function. The implementation of the `__getstate__` and 
`__setstate__` functions are required to sure that the Python does not attempt
to pickle the `libRoadRunner` object.

## Example code

The code for the examples on this user documentation can be found at: https://github.com/EPCCed/pynmmso-examples

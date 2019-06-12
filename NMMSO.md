Python implementation of the Niching Migratory Multi-Swarm Optimser, described in: _“Running Up Those Hills: Multi-Modal Search with the Niching Migratory Multi-Swarm Optimiser”_ by Jonathan E. Fieldsend published in Proceedings of the IEEE Congress on Evolutionary Computation, pages 2593-2600, 2014 (http://hdl.handle.net/10871/15247)

Please reference this paper if you undertake work utilising this code.

The examples on this page can be obtained from: https://github.com/EPCCed/pynmmso-examples

Code to run benchmark problems using `pynmmso` can be found at: https://github.com/EPCCed/pynmmso-benchmarking

This work was supported by the Engineering and Physical Sciences Research Council (grant number [EP/N018125/1](https://gow.epsrc.ukri.org/NGBOViewGrant.aspx?GrantRef=EP/N018125/1))

## Install pynmmso

The Python implementation of NMMSO requires Python 3 and Numpy (https://www.numpy.org/).

You can install pynmmso using pip:

```
pip install pynmmso
```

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

## Tracing the algorithm's progress

It is possible to trace the progress of the algorithm using the `TraceListener` class.  This class 
will print out various events as the algorithm progresses.

To use the trace listener create an instance of `TraceListener` and add it `Nmmso` using the `add_listener` method, as show in the following code:

```
from pynmmso import Nmmso
from pynmmso.listeners import TraceListener


class MyProblem:
    @staticmethod
    def fitness(params):
        x = params[0]
        return -x**4 + x**3 + 3 * x**2

    @staticmethod
    def get_bounds():
        return [-2], [2]


def main():
    number_of_fitness_evaluations = 1000
    nmmso = Nmmso(MyProblem())
    nmmso.add_listener(TraceListener(level=2))
    my_result = nmmso.run(number_of_fitness_evaluations)
    for mode_result in my_result:
        print("Mode at {} has value {}".format(mode_result.location, mode_result.value))


if __name__ == "__main__":
    main()
```

This will produce output like:

```
Finished iteration 1, evaluations this iteration: 2, total evaluations: 2, number of swarms: 1
Swarm 1 : location: [1.40379509]  value 4.794873063121841
Finished iteration 2, evaluations this iteration: 3, total evaluations: 5, number of swarms: 1
Swarm 2 : location: [1.61728364]  value 5.235599816067043
Finished iteration 3, evaluations this iteration: 3, total evaluations: 8, number of swarms: 1
Swarm 2 : location: [1.61728364]  value 5.235599816067043
Finished iteration 4, evaluations this iteration: 4, total evaluations: 12, number of swarms: 2
Swarm 4 : location: [-0.93779812]  value 1.040175785964252
Swarm 2 : location: [1.61728364]  value 5.235599816067043

...

Finished iteration 172, evaluations this iteration: 5, total evaluations: 1000, number of swarms: 2
Swarm 2 : location: [1.65586878]  value 5.247909825050277
Swarm 119 : location: [-0.90599947]  value 1.0450588457540504
Mode at [1.65586878] has value 5.247909825050277
Mode at [-0.90599947] has value 1.0450588457540504
```

The `TraceListener` class has 5 levels of detail, numbered 1 to 5. The higher the number the greater the level of detail that will be printed.  For example, level 5 produces output like:

```
================================================================================
Starting iteration 1
Evaluation 1: location [0.48526538], value is 0.7652669703650047
Created swarm 1 at random location [0.48526538], value is 0.7652669703650047
Merging swarms...
Finished merging swarms
Incrementing swarms...
Added particle to swarm 1, it now has 2 particles
Evaluation 2: location [1.4851649], value is 5.027816820120897
Swarm 1 has found a new peak at location [1.4851649] with value 5.027816820120897, old location was [0.48526538] old value was 0.7652669703650047
Finished incrementing swarms
Hiving swarms...
Finishing hiving swarms
Finished iteration 1, evaluations this iteration: 2, total evaluations: 2, number of swarms: 1
  This iteration: new location evals = 1 mid evals = 0 evol modes = 0 rand modes = 1 hive samples = 0
Swarm 1 : location: [1.4851649]  value 5.027816820120897
================================================================================
Starting iteration 2
Evaluation 3: location [-1.18344017], value is 0.5826616426470959
Created swarm 2 at random location [-1.18344017], value is 0.5826616426470959
Merging swarms...
Evaluation 4: location [0.15086237], value is 0.07119391318135357
Finished merging swarms
Incrementing swarms...
Added particle to swarm 1, it now has 3 particles
Added particle to swarm 2, it now has 2 particles
Evaluation 5: location [1.48018674], value is 5.015603521648398
Evaluation 6: location [-1.65347659], value is -3.793298499035135
Finished incrementing swarms
Hiving swarms...
Finishing hiving swarms
Finished iteration 2, evaluations this iteration: 4, total evaluations: 6, number of swarms: 2
  This iteration: new location evals = 2 mid evals = 1 evol modes = 0 rand modes = 1 hive samples = 0
Swarm 1 : location: [1.4851649]  value 5.027816820120897
Swarm 2 : location: [-1.18344017]  value 0.5826616426470959

...

================================================================================
Starting iteration 167
Evaluation 997: location [-1.27455005], value is 0.16402694591235445
Created swarm 167 at random location [-1.27455005], value is 0.16402694591235445
Merging swarms...
Evaluation 998: location [-1.09021473], value is 0.8572157049274542
Swarm 167 has found a new peak at location [-1.09021473] with value 0.8572157049274542, old location was [-1.27455005] old value was 0.16402694591235445
Merged swarm 167 into swarm 42 as midpoint was fitter
Evaluation 999: location [0.37499465], value is 0.4548208250629029
Finished merging swarms
Incrementing swarms...
Moved particle of swarm 42
Moved particle of swarm 3
Evaluation 1000: location [-0.90571666], value is 1.0450588174756557
Evaluation 1001: location [1.65613961], value is 5.247909202978447
Finished incrementing swarms
Hiving swarms...
Evaluation 1002: location [1.73283449], value is 5.195055268633561
Finishing hiving swarms
Finished iteration 167, evaluations this iteration: 6, total evaluations: 1002, number of swarms: 2
  This iteration: new location evals = 2 mid evals = 2 evol modes = 0 rand modes = 1 hive samples = 1
Swarm 42 : location: [-0.9058794]  value 1.0450589244330697
Swarm 3 : location: [1.6558687]  value 5.247909825050132
Mode at [-0.9058794] has value 1.0450589244330697
Mode at [1.6558687] has value 5.247909825050132
```

## Advice for usage

### Finding mimima

The implementation is written to discover maxima. To discover minima simply change the sign of the value returned by the `fitness` function.  For example, to find the minima of function f(x) you can instead find the maxima of -f(x).

### The number of fitness evaluations 

The overall algorithm runtime is determined by the number of fitness evaluations that are carried out. The appropriate number of evaluations varies from problem to problem. It is best to experiment with the number of evaluations and observe when the discovered modes have become stable.

Note that if you execute `nmmso.run(50000)` it will run until 50,000 fitness evaluations have occurred.  If you then execute `nmmso.run(100000)` it will *continue where it left off* and run until a total of 100,000 fitness evaluations have occurred.  This it is possible to keep extending the search when using the `run` function.  Alternatively, you may use the `iterate` function are described below.

### Using uniform parameter ranges

The NMMSO algorithm makes use of Euclidean distance between locations in parameter space. This can cause problems if the parameters of the problem space have significantly different ranges. Users are strongly advised to ensure that search range of all parameters is of a similar magnitude.

The easiest way to ensure all parameters ranges are of a similar magnitude is to wrap your problem class
inside an instance of the `UniformRangeProblem`.  This new problem class will now map all parameters onto the range [0..1].  The NMMSO algorithm will now execute in this mapped problem space.

The `UniformRangeProblem` class contains a function `remap_parameters` which when given an array of parameter values in the new problem space will map them to the original space.  If the `Nmmso` class if given a problem object that implements the `remap_parameters` function it will automatically use it inside the `run` and `get_results` functions so that the results returned are always in the original problem space.

Note that the `TraceListener` class will display parameter values in the new internal uniform range space and the various attributes of the `Swarm` objects will also contain parameters in this space.  The `remap_parameters` function of the `UniformRangeProblem` class can be used to convert uniform range parameter space into the original
parameter space.

The following code shows how this UniformRangeProblem is used:

```
from pynmmso import Nmmso
from pynmmso.wrappers import UniformRangeProblem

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
    problem = UniformRangeProblem(MyProblem())
    nmmso = Nmmso(problem)
    my_result = nmmso.run(number_of_fitness_evaluations)
    for mode_result in my_result:
        print("Mode at {} has value {}".format(mode_result.location, mode_result.value))

    # The internals of the Nmmso object will be in the uniform parameter space
    for swarm in nmmso.swarms:
        print("Swarm id: {} uniform parameter space location : {}  original parameter space location: {}".format(
            swarm.id, swarm.mode_location, problem.remap_parameters(swarm.mode_location)))


if __name__ == "__main__":
    main()
```

### Choosing the number of particles per swarm

How should one choose the number of particles per swarm? One option is to use 10D where D is the number of dimensions of the problem.  This, however, does not scale well for larger values of D. The author of NMMSO and other researchers have successfully used the following equation to determine swarm size: (4 + floor(3*log(D))).  This is the default value used by `Nmmso`.


## Stepping through the algorithm one iteration at a time

For some tasks it can be useful to step through the algorithm one iteration at a time and observe the current status of the swarms after each iteration.  For example, this can be useful is you wish to calculate how quickly the algorithm converges to a solution.

To run a single iteration of the algorithm the `iterate` method of `Nmmso` can be used.  This will run a single iteration and therefore allows you to analyse the status of the algorithm after each iteration using the various attributes of the `Nmmso` and `Swarm` classes as described above.

For example, the following code iterates through the algorithm and prints the number of particles in each swarm as it goes:

```
from pynmmso import Nmmso


class MyProblem:
    @staticmethod
    def fitness(params):
        x = params[0]
        return -x**4 + x**3 + 3 * x**2

    @staticmethod
    def get_bounds():
        return [-2], [2]


def main():
    number_of_fitness_evaluations = 1000

    nmmso = Nmmso(MyProblem())

    while nmmso.evaluations < number_of_fitness_evaluations:
        nmmso.iterate()
        for swarm in nmmso.swarms:
            print("Swarm {} has {} particles.".format(swarm.id, swarm.number_of_particles))

    for mode_result in nmmso.get_result():
        print("Mode at {} has value {}".format(mode_result.location, mode_result.value))


if __name__ == "__main__":
    main()
```


## Writing your own listener classes

The `TraceListener` described above is just one implementation of a listener class that can receive
notification of events as the algorithm executes.  You may wish to write you own listener classes
that receive these events.

A listener class must implement the following functions, none of which return any values:

* `set_nmmso(self, nmmso)` : the correct way to get the `Nmmso` object into the listener class. The listener class can then store this and use it to inspect the `Nmmso` object at any time.  This will be the first function called.
 
* `iteration_started(self)` : called when a new iteration is started.

* `location_evaluated(self, location, value)` : called whenever a new location in parameter space has been evaluated.  `location` is a numpy array of parameter values and `value` is the fitness value for this location.

* `swarm_peak_changed(self, swarm, old_location, old_value)` : called when a swarm's peak location has changed.

* `swarm_created_at_random(self, new_swarm)` : called when a new swarm has been created at a random location.

* `swarm_created_from_crossover(self, new_swarm, parent_swarm1, parent_swarm2)` : called when a new swarm has been created at a location produced by crossover from two other swarms.

* `merging_started(self)` : called when the merging stage has started.

* `merged_close_swarms(self, swarm1, swarm2)` : called when two swarms have been merged because them were close.  `swarm2` will be merged into `swarm1`.

* `merged_saddle_swarms(self, swarm1, swarm2)` : called when two swarms have been merged because the midpoint between them is fitter than both swarms. `swarm2` will be merged into `swarm1`.

* `merging_ended(self)` : called when the merging stage has completed.

* `incrementing_swarms_started(self)` : called when the swarm incrementing stage has started.

* `swarm_added_particle(self, swarm)` : called when a particle has been added to a swarm.

* `swarm_moved_particle(self, swarm)` : called when a particle has been moved.

* `incrementing_swarms_ended(self)` : called when the swarm incrementing stage has finished.
        
* `hiving_swams_started(self)` : called when the swarm hiving stage has been started.

* `hiving_new_swarm(self, new_swarm, parent_swarm)` : called when a new swarm is hived from a parent swarm.

* `hiving_swarms_ended(self)` : called when the swarm hiving stage has completed.

* `iteration_ended(self, n_new_locations, n_mid_evals, n_evol_modes, n_rand_modes, n_hive_samples)` : called when an iteration has completed.
    * `n_new_locations` : number of fitness evaluations when incrementing the swarms in this iteration
    * `n_mid_evals` : number of midpoint fitness evaluations when merging in this iteration
    * `n_evol_modes` : number of fitness evaluations when evolving new swarms in this iteration
    * `n_rand_modes` : number of fitness evaluations when generating a new swarm at a random location in this iteration
    * `n_hive_samples` : number of fitness evaluation during the hive process in this iteration

* `max_evaluations_reached(self)` : called when the specified maximum number of evaluation has been reached in this call to `run`.

To help implement listeners there is a BaseListener class that implements empty versions of all these functions.
If you do not wish to implement most of the functions then it makes sense to inherit from this base class.

You can do many things with listeners. As an example, here is the code for a listener that records the number of swarms per iteration:

```
from pynmmso.listeners import BaseListener


class MyListener(BaseListener):

    def __init__(self):
        self.nmmso = None
        self.iterations = 0

    def set_nmmso(self, nmmso):
        self.nmmso = nmmso

    def iteration_ended(self, n_new_locations, n_mid_evals, n_evol_modes, n_rand_modes, n_hive_samples):
        self.iterations += 1
        print("{},{}".format( self.iterations, len(self.nmmso.swarms)))
```

To use this listener it must be added to the `Nmmso` object using the `add_listener` method:

```
    number_of_fitness_evaluations = 1000
    nmmso = Nmmso(MyProblem())
    nmmso.add_listener(MyListener())
    my_result = nmmso.run(number_of_fitness_evaluations)
```

It is possible to add multiple listeners to an instance of `Nmmso` by calling `add_listener` multiple times.


## Using parallelism

NMMSO's supports parallel execution using either Python's [Process-based parallelism](https://docs.python.org/3.4/library/multiprocessing.html) model or MPI.  The process-based approach is best if you wish to run on a multicore machine while the MPI approach is best if you wish to run over a cluster of computers.

NMMSO's parallelism is based on the assumption that the fitness function evaluations dominate the runtime of the algorithm.  This is probably not the case for simple mathematical functions of the type used in the examples above but is very likely to be true for more complex scenarios such as when the fitness function requires executing one or more simulations and comparing the simulations' outputs with experimental data.

When either of the parallel approaches in used NMMSO execute some of the fitness function evaluations in parallel. There are two points in the algorithm where parallel fitness function evaluations are possible.  These are:

* When incrementing the swarms, where there will be a fitness function evaluation for each swarm (up to a configurable maximum number of swarms to evolve (see the `max_evol` parameter of `Nmmso`))
* When merging swarms, where the mid-point between swarms will be evaluated.

Of these two points the first one is likely to be the place were the algorithm can make the greatest most use of parallelism. The more swarms that the algorithm maintains the greater the opportunity for parallelism.  The number of swarms the algorithm maintains is unbound but will closely correspond to the number of optima in the problem.

Parallelism uses worker task processes that are given parameter space values, evaluate the fitness function, and return the fitness value. The controller process runs the NMMSO algorithm and hands out the fitness function evaluations to the worker tasks. 

It is possible to use the `ParallelPredictorListener` class to obtain a estimate of the minimum runtime (as a percentage of the sequential runtime) that could be obtained using parallelism with different numbers of workers. This minimum runtime assumes that fitness evaluations totally dominate the execution time and that the overhead of using parallelism is negligible.  These are often optimistic assumptions.

The following code uses a `ParallelPredictorListener` to estimate the possible advantages of parallelism for the 2D example above:

```
from pynmmso import Nmmso
from pynmmso.listeners import ParallelPredictorListener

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

    parallel_predictor = ParallelPredictorListener()
    nmmso.add_listener(parallel_predictor)

    nmmso.run(number_of_fitness_evaluations)

    for mode_result in nmmso.get_result():
        print("Mode at {} has value {}".format(mode_result.location, mode_result.value))

    parallel_predictor.print_summary()


if __name__ == "__main__":
    main()
```

An example of the output produced below.  Note that the output may vary for each run.

```
Mode at [-0.90627021  1.65566419] has value 6.292967646772195
Mode at [1.65586885 1.65586886] has value 10.495819650100618
Total number of fitness evaluations: 5002
Maximum number of workers: 5
2 workers, effective evaluations 3422, minimum runtime as percentage of sequential runtime: 68.41%
4 workers, effective evaluations 2822, minimum runtime as percentage of sequential runtime: 56.42%
6 workers, effective evaluations 2806, minimum runtime as percentage of sequential runtime: 56.10%
8 workers, effective evaluations 2806, minimum runtime as percentage of sequential runtime: 56.10%
10 workers, effective evaluations 2806, minimum runtime as percentage of sequential runtime: 56.10%
12 workers, effective evaluations 2806, minimum runtime as percentage of sequential runtime: 56.10%
16 workers, effective evaluations 2806, minimum runtime as percentage of sequential runtime: 56.10%
32 workers, effective evaluations 2806, minimum runtime as percentage of sequential runtime: 56.10%
64 workers, effective evaluations 2806, minimum runtime as percentage of sequential runtime: 56.10%
128 workers, effective evaluations 2806, minimum runtime as percentage of sequential runtime: 56.10%
```

This output shows that the total number of fitness evaluations is 5,002.  The maximum number of workers that would result in any performance gain is 5.  Introducing two workers would lead to 3,422 *effective evaluations*.  Fitness evaluations that occur in parallel count as just one effective evaluation.  For example, if 8 fitness evaluations could be executed in parallel over 2 workers then that would count as only 4 effective evaluations.

With two workers the minimum runtime is 68.41% of the sequential runtime.  With 4 workers this drops a little to 56.42% but there is little to be gained by increasing to 6 workers or beyond.

Note that in this particular case the fitness function is quick to calculate so in practice adding 2 workers is unlikely to result in any significant performance gain but in cases where the fitness function requires a lot of calculation parallelism may offer some useful advantages.

### Process-based parallelism

To use Python's process-based parallelism to implement workers you must pass an instance of `MultiprocessorFitnessCaller` when creating `Nmmso`.  The instance of `MultiprocessorFitnessCaller`
is created with an argument that specifies the number of workers to create. When you are finished
with `Nmmso` you must called the `finish` function your instance of the `MultiprocessorFitnessCaller`
class.

The following code runs NMMSO using 4 worker processes:

```
from pynmmso import Nmmso
from pynmmso import MultiprocessorFitnessCaller

class MyProblem:
    @staticmethod
    def fitness(params):
        x = params[0]
        return -x**4 + x**3 + 3 * x**2

    @staticmethod
    def get_bounds():
        return [-2], [2]


def main():
    number_of_fitness_evaluations = 1000
    num_workers = 4
    my_multi_processor_fitness_caller = MultiprocessorFitnessCaller(num_workers)
    nmmso = Nmmso(MyProblem(), fitness_caller=my_multi_processor_fitness_caller)
    my_result = nmmso.run(number_of_fitness_evaluations)
    my_multi_processor_fitness_caller.finish()

    for mode_result in my_result:
        print("Mode at {} has value {}".format(mode_result.location, mode_result.value))

if __name__ == "__main__":
    main()
```

#### Pickling the problem class

When using process-based parallelism the instance of the problem class will be send to the worker processes. To send the instance to the workers it will be serialised using Pythons pickle functionality.  It is up to you to ensure 
that your problem class can be pickled. 

### Multiprocess rather than multiprocessing

The `MultiprocessorFitnessCaller` class uses the python [`multiprocess`](https://pypi.org/project/multiprocess/) package rather than the standard python `multiprocessing`.  The `multiprocess` package includes improvements over the
standard package that, among other things, supports better integration with Jupyter Notebooks on Windows platforms.

### MPI

The MPI implementation is not yet available.  We expect it to be released soon.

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

## Credits

The following people have contributed to this project:

* Professor Jonathan Fieldsend, Computer Science, University of Exeter
* Dr Ozgur Akman, Mathematics, University of Exeter
* Dr Khulood Alyahya, Computer Science, University of Exeter
* Ally Hume, EPCC, University of Edinburgh
* Dr Chris Wood, EPCC, University of Edinburgh
* Dr Neelofer Banglawala, EPCC, University of Edinburgh
* Professor Andrew J Millar, Chair of Systems Biology, The University of Edinburgh
* Dr Kevin Doherty
* Benjamin J. Wareham

Thanks to the following people for feedback and suggested improvements:

* George De Ath

Thanks to the following tools used to produce the graphs on this page:

* Desmos (https://www.desmos.com)
* Academo (https://academo.org/demos/3d-surface-plotter)
* libRoadRunner (http://libroadrunner.org/)

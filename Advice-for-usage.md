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

```python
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

```python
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

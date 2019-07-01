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

The `MultiprocessorFitnessCaller` class uses the python [`multiprocess`](https://pypi.org/project/multiprocess/) package rather than the standard python `multiprocessing`.  The `multiprocess` package includes improvements over the standard package that, among other things, supports better integration with Jupyter Notebooks on Windows platforms.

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

<!--
### MPI

The MPI implementation is not yet available.  We expect it to be released soon.
-->
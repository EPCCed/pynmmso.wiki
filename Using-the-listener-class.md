## Tracing the algorithm's progress

It is possible to trace the progress of the algorithm using the `TraceListener` class.  This class 
will print out various events as the algorithm progresses.

To use the trace listener create an instance of `TraceListener` and add it `Nmmso` using the `add_listener` method, as show in the following code:

```python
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

```python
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

```python
    number_of_fitness_evaluations = 1000
    nmmso = Nmmso(MyProblem())
    nmmso.add_listener(MyListener())
    my_result = nmmso.run(number_of_fitness_evaluations)
```

It is possible to add multiple listeners to an instance of `Nmmso` by calling `add_listener` multiple times.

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

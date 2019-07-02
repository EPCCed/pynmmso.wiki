## Contents

* [Home](.)
   - [Introduction](Home#introduction)
   - [Installation](Home#install-pynmmso)
   - [Example code](Home#example-code)
   - [Bugs](Home#bugs)
   - [Credits](Home#credits)
* [Basic Usage](Basic-usage)
   - [A 1D example](Basic-usage#a-one-dimensional-example)
   - [A 2D example](Basic-usage#a-two-dimensional-example)
* [General advice for using pynmmso](Advice-for-usage)
   - [Finding minima](Advice-for-usage#finding-mimima)
   - [Changing the number of fitness evaluations](https://github.com/EPCCed/pynmmso/wiki/Advice-for-usage#the-number-of-fitness-evaluations)
   - [Using uniform parameter ranges](Advice-for-usage#using-uniform-parameter-ranges)
   - [Choosing the number of particles per swarm](Advice-for-usage#choosing-the-number-of-particles-per-swarm)
   - [Stepping through the iterations](Advice-for-usage#stepping-through-the-algorithm-one-iteration-at-a-time)
* [More advanced topics](More-advanced-topics)
   - [Arguments to the NMMSO class](More-advanced-topics#arguments-to-nmmso-class)
   - [Methods of the NMMSO class](More-advanced-topics#methods-of-nmmso-class)
   - [Attributes of the NMMSO and Swarm classes](More-advanced-topics#attributes-of-the-nmmso-and-swarm-classes)
* [Using pynmmso with libRoadRunner & SBML](Using-NMMSO-on-SBML-models-with-libRoadRunner)
* [Advanced: using pynmmso in a parallel environment](Parallelising)
* [Advanced: using the listener class](https://github.com/EPCCed/pynmmso/wiki/Using-the-listener-class:-tracing-the-algorithm's-progress)
   - [Tracing the algorithm's progress](Using-the-listener-class#tracing-the-algorithms-progress)
   - [Writing your own listener class](Using-the-listener-class#writing-your-own-listener-classes)

## Introduction

pynmmso is a python implementation of the Niching Migratory Multi-Swarm Optimser, described in: _“Running Up Those Hills: Multi-Modal Search with the Niching Migratory Multi-Swarm Optimiser”_ by Jonathan E. Fieldsend published in Proceedings of the IEEE Congress on Evolutionary Computation, pages 2593-2600, 2014 (http://hdl.handle.net/10871/15247)

Please reference this paper if you undertake work utilising this code.

The examples on this page can be obtained from: https://github.com/EPCCed/pynmmso-examples

Code to run benchmark problems using `pynmmso` can be found at: https://github.com/EPCCed/pynmmso-benchmarking

## Install pynmmso

The Python implementation of NMMSO requires Python 3 and Numpy (https://www.numpy.org/).

You can install pynmmso using pip:

```python
pip install pynmmso
```

## Example code

The code for the examples in this documentation can be found at https://github.com/EPCCed/pynmmso-examples.

There are also examples showing how to use both the simple fitness caller and the multiprocess fitness caller in a Jupyter notebook.

## Bugs

Bugs can be reported [via Github](https://github.com/EPCCed/pynmmso/issues). We'd also be keen for feedback on this documentation and the examples provided.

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

Thanks to the following tools used to produce the graphs on this documentation:

* Desmos (https://www.desmos.com)
* Academo (https://academo.org/demos/3d-surface-plotter)
* libRoadRunner (http://libroadrunner.org/)

This work was supported by the Engineering and Physical Sciences Research Council (grant number [EP/N018125/1](https://gow.epsrc.ukri.org/NGBOViewGrant.aspx?GrantRef=EP/N018125/1))

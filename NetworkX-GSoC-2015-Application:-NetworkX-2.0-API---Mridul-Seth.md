## About Me

**Name**: Mridul Seth <br/>
**University**: BITS Pilani, India <br/>
**E-Mail**: seth.mridul@gmail.com <br/>
**GitHub**: MridulS <br/>
**IRC**: mridul_seth

## Background

--------------- TODO ---------------

## About the Project 

As NetworkX moves towards NetworkX 2.0 and an iterator/generator reporting model, implementing a better, less redundant API is a must for NetworkX.
The central idea of this project (proposal) is to offer to a modernised API, clean up and review the existing code, and update the documentation as required.
The most important part of the project is to define an appropriate design specification. Further the redesigned API should have a feasible design plan and shouldn't affect (lower) the performance drastically. The next part would be to implement it and do performance testing and compare it with the old API. 
There are many ideas discussed in [#1246](https://github.com/networkx/networkx/issues/1246).
This new API should be able to give an unified interface to access graph data which should be independent of the base class, it could be OrderedGraph, ThinGraph, etc. which is implemented in [#1314](https://github.com/networkx/networkx/pull/1314). It should also work with alternate backends like a SQL based.
Currently Di/Multi/Graphs have different APIs, this project would also further investigate the idea of having a unified API for different base classes. [#1246 comment](https://github.com/networkx/networkx/issues/1246#issuecomment-73827675).

The three tentative project deliverables:
* Rename the ``_iter``-suffixed functions over their unsuffixed counterparts
* Investigate and implement a generic interface for accessing graph data
* Use the opportunity presented by a reorganization to implement efficient code for Python 2&3

For functions like ``neighbors``/``edges``/``adjacency`` which have two functions to report their data, one which returns a list ``func`` and the other returns an iterator ``func_iter``. As we are moving towards a iterator reporting paradigm for 2.0 API, the functions returning lists will be changed to return iterators and thus the ``_iter`` suffix will be retired. This would be a backward-incompatible change.<br/>
The third part will be implemented at the same time while working on part 1 and part2. Python 3 is required for iterating. Efficiency could be improved for Python 2 with the use of the [future](http://python-future.org) package. This package offers `range` as an alias for `xrange` in Python 2 and functions to [efficiently iterate over dictionaries](http://python-future.org/compatible_idioms.html#dictionaries). Thus making the code more cleaner and easier to maintain.

Will update this as discussed in [#1382](https://github.com/networkx/networkx/issues/1382)

The project will end with updating the documentation, unit tests, adding more examples, and writing a wrap up report on significant changes in NetworkX 2.0



## Timeline 


A rough timeline:

##### April 27 - May 25 (Pre GSoC Period)
* Working on issues and pending PRs in https://github.com/networkx/networkx/milestones/networkx-2.0
* Discussion about the API Design specification 

#####  May 25 - June 30
* Working on renaming _iter functions.
* Updating the documentation and tests as necessary. 
* Further discussion about the API design.
* Cleaning and reorganising the current codebase as required and decided. 

##### July 1 - August 21
* Working on the implementation of the new API design.
* Cleaning and reorganising the current codebase as required and decided. 

##### August 1 -   (Post GSoC)
* Continue working on the new API design and get it ready for the next major version release. :)


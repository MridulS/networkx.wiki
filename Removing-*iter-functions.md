This is my general workflow while removing *iter functions. This has worked till now for `G.edges()`, `G.neighbors()`, `G.successors()`, `G.predeccessors()`:
* Comment out `func()` and rename `func_iter()` to `func` in `networkx/classes/graph/py`.
* Do the same for Di/MultiGraphs classes.
* run nosetests for python 3
* then begins the long journey of fixing those tests and trying to figure out the best way to change the code
* run nosetests for python 2
* fix if any failures pops up
* run `grep -rnw networkx/ -e "func_iter"`
* sometimes if tests don't have complete coverage the above step gives out the place where `func_iter` is used. This thing happened [here](https://github.com/networkx/networkx/pull/1569)
* go through the changes, and I try to make sure everything is sorted out
* delete the initial commented out code
* `git add .` `git commit -m "commit message"` `git push origin funciter` :)

NOTE: There are references to `func_iter` outside `networkx/networkx`. For example in `networkx/examples`. I will update them before the merge to master.
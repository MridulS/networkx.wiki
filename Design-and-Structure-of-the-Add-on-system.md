_As discussed on or before May 18, 2015_

* **NetworkX proper package**
  * `networkx.addons`
    * `__init__.py`

    Names of all the supported add-ons so far could be retrieved from its `__all__` and this module will contain information about the add-on history and the paradigm for future implementations. Add-on specific information e.g. release support, maintainer(s) should be put inside `<add-on>.py`.
After the GSoC 2015 project, it will contain `['metis', 'lemon', 'nxplot']`. 
    *Note : nxplot(name to be discussed) would be the name of the library used for graph drawing e.g. nxplot.draw(G) or nxplot.draw_circular(G)*

      * `<add-on>.py`
      
      This will try to import the `networkx_<add-on>` library which is to be installed through the `networkx-<add-on>` repository hosted under networkx umbrella. 

        For example, `lemon.py` will contain
        ```python
        try:
            from networkx_lemon import *
        except ImportError:
            print("Please install networkx-lemon to use this add-on")
        ```
        In this way, the `lemon` namespace will hold all the functions of `networkx_lemon`. So, the API for `some_func()` from `networkx_lemon` library is going to be `lemon.some_func()`.

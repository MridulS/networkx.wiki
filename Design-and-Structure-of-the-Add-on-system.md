_As discussed on or before May 18, 2015_

* NetworkX proper package
  * `networkx.addon`
    * `__init__.py`

      Names of all the supported add-ons so far could be retrieved from its `__all__` and information related to particular add-on e.g. supported realease, maintainer(s), etc. will be present in this module.
After the GSoC 2015 project, it will contain `['metis', 'lemon', 'nxplot']`. 
      *Note : nxplot(name to be discussed) would be the name of the library used in graph drawing e.g. nxplot.draw(G) or nxplot.draw_circular(G)*

      * `<add-on>.py`
      
      This will try to import the `networkx-<add-on>` library. For example, `lemon.py` will contain
    ```python
    try:
        import networkx-lemon as lemon
    except ImportError:
        print("Please install networkx-lemon to use this add-on")
    ```


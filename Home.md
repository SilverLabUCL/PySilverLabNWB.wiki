# Silver Lab API for NWB 2 in Python

Eventually we might add some more structured project documentation here. For now I'm just dumping links to various bits I've written over the last few years.

* [Processing flowchart](https://www.draw.io/#G0BxLXAOoZdsALaUJyNkZacEhNLTQ)
* [Initial requirements capturing](https://docs.google.com/spreadsheets/d/13Uw3mjG9J5EsI2QyFz9RftbIfWFXzXm3KrE9SLq8wrU/edit#gid=1812956722)
* [Discussion of data layout in NWB1](https://github.com/SilverLabUCL/AnalysisPipeline/issues/4)

* [pynwb documentation](https://pynwb.readthedocs.io/en/stable/index.html)

## Other things to look into, potentially

* https://datajoint.io/

## Releasing to PyPI

A reminder of the steps needed for a clean release to PyPI
* update the [change log file](https://github.com/SilverLabUCL/PySilverLabNWB/blob/master/CHANGELOG.rst)
* make a Github release
* (optional) follow the [packaging instructions](https://packaging.python.org/tutorials/packaging-projects/), upload to TestPyPI and check installation from TestPyPI works
* follow the instructions further to make a full PyPI release
* increment the version
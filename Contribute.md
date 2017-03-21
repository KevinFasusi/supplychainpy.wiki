# Contribute

The aim of this section, is to assist those seeing to contribute. This section covers:

1. <a href="#How">How to contribute</a>
2. <a href="#Settings">Setting up a Development Environment</a>
3. <a href="#Structure">Library Structure</a>
4. <a href="#Contribution">Your Code Contribution</a>
5. <a href="#Issues">Open Issues</a>
6. <a href="#Slack">Join the Slack Channel</a>


<a name="How"/>
## How to Contribute

To contribute, fork the [repo](https://github.com/KevinFasusi/supplychainpy) and clone to your system using:

```
$ git clone https://github.com/<name-of-your-repo>/supplychainpy
```

<a name="Settings"/>
## Setting up a Development Environment

A development environment can be set up using the Anaconda package management environment provided by Continuum Analytics.

### Set up Conda Environment

1. Install Anaconda from [Continum Analytics](https://www.continuum.io/downloads). 

2. Create a conda environment substituting `environment-name` with a memorable name:

    ```
    $ conda create -n environment-name python=3.5
    ```
    
3. Activate the environment:
    
    **Windows**
    
    ```
    C:\ activate environment-name 
    ```
    
    **nix**
    
    ```
    $ source activate environment-name
    ```
    
4.    Install requirements for development (make sure you are in the root folder of the supplychainpy library check to see if you can see the dev_requirements.txt file in the current folder with 'DIR' or 'ls' on Windows or nix respectively):
    
    ```
    $ pip install dev_requiments.txt
    
    ```
    
5. Run all the unit test to verify your environment is setup correctly. This may take a little time depending on your machine, maybe get some coffee. If any of the tests fail due to missing package, install the missing package:

    ```
    $ python -m unittest discover tests/    
    ```    

6. All good? Awesome! Happy Deving (if not check the issues board and raise a new [issue](https://github.com/KevinFasusi/supplychainpy/issues) and label as a bug and copy and paste the output. In addition to posting a bug hop on <a href="#Slack"> slack</a>).

<a name="Structure"/>
## Library Structure

The library is structured for ease of maintenance. There is a separation between public and private modules, making refactoring or reimplementation less likely to break contracts and minimise non-compatible change to the API. This is a constant battle and the aim is to keep improving.

### Public API

The public API consists of the following modules:

- model_inventory.py
- model_decisions.py
- model_demand.py
- model_distribution.py
- model_production.py
- model_warehouse.py
- simulate.py

### Supporting Modules

(link the list of supporting modules to the documentation and docstrings.)

### Reporting Package

Most of the public API modules have corresponding packages with the 'model_' prefix removed, containing the supporting classes and modules. This separation of concerns allows for changes in the logic without breaking contracts making it easier for the refactoring.

### Supporting Documentation

Each issue marked as 'community' will contain information on what is required. Any relevant module and class will also be specified. 

Some tests for the public API may already be written. The tests can be essential or for guidance and will be indicated accordingly. It is expected that any other tests required will also be added by the contributor, to maintain a high level of coverage.

<a name="Contribution"/>
## Your Code Contribution 

As much as possible, following the usual rules for good design is expected.

- Don't repeat yourself (DRY). 
- Small functions, single purpose functions (as much as possible)
- Aim for orthogonality (package independence).
- Careful consideration of third party dependencies (let's talk about [it](mailto:kevin@supplybi.com))


Comments can quickly become obsolete and litter the code base, so use them sparingly.

### Docstrings with Examples

For all functions please provide docstrings and examples. The [Google](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) style format followed in this library. If you are using an IDE like [Pycharm](https://www.jetbrains.com/pycharm/?fromMenu) then you can set this style as a [default](https://www.jetbrains.com/help/pycharm/2016.3/python-integrated-tools.html).

### Documentation

All public APIs must be accompanied by documentation in addition to the docstrings. The documentation should detail the functionality and how to use it in a given context. The documentation is located in the docs folder. 

Sphinx is used to compile the documentation. All of the documentation is written in restructured text. The markup language guide for rst can be found [here]()
Add documentation with the following steps:

1. Add an '.rst' file to the main docs folder. Give the file an obvious file name that corresponds to the feature you have implemented. 

2. Title the file and document the feature.

3. Add the new file's name to the index.rst file.

4. From the command line navigate to the `docs/` folder and run the following command (make sure you are in the environment with all the dev dependencies installed):
    
    ```
    $ make clean
    $ sphinx-apidocs -o . ../supplychainpy -f
    $ make html
    ```
    
    
<a name="Issues"/> 
## Open Issues Specifically Marked as Community


<a name="Slack"/>
## Join the Slack Channel

Reach out, we want to build a friendly collaborative environment with plenty of healthy debate about the direction and the code. Send an [email](mailto:kevin@supplybi.com) requesting an invite to our slack channel and we will get back to you ASAP.
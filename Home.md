# Required Software  
* [Django v.1.8](https://www.djangoproject.com/download/)  
* [Python v.3.4.3](https://www.python.org/download/releases/3.4.3/)  
* [mpld3](http://mpld3.github.io/install.html) - requires [matplotlib v.1.3+](http://matplotlib.org/) and [jinja2 v.2.7](http://jinja.pocoo.org/)  
* [pymongo](https://api.mongodb.org/python/current/installation.html)

## Django
Django is a python powered web framework.  With several versions of the framework available, the latest release, version 1.8, was selected due to its improved security layer but version 1.8 demands the latest version of python.  The framework is most likely heavier than the current needs to support the site, but it will allow considerable scalability if the site requirements grow.  An alternate and much lighter framework that may fully address the current requirements is [Flask](http://flask.pocoo.org/).

## Python
Django 1.8 requires Python version 3.4 which will be in conflict with the Python versions integrated into the current Ubuntu distributions.  To maintain your system Python libraries along side version 3.4, refer to [Recommened Software](#Recommened-Software) below.  

## mpld3
mpld3 integrates matplotlib with d3js and allows the rendering of sophisticated graphs to a webpage.  In addition to the primary requirements listed above, mpld3 requires [matplotlib v.1.3+](http://matplotlib.org/) and [jinja2 v.2.7](http://jinja.pocoo.org/) as documented on the [mpld3 install page](http://mpld3.github.io/install.html)

## pymongo
Reveal itself uses [mongoDB](https://www.mongodb.org/) as its data service.  pymongo provides a driver to support python interface with the Reveal database.

# Recommended Software
* [Python Version Management - pyenv](https://github.com/yyuu/pyenv) 
    
## pyenv
Allows the maintenance of multiple versions of python on a single machine so that system libraries do not have to be overwritten and paths to compatible versions are maintained for a given piece of software.  I highly recommend using pyenv to ensure standard distribution system libraries are maintained and no worry access to the appropriate python library is guaranteed.

# Installation

Once you have met the requirements and cloned the repository you will have to instantiate the site's internal database.  In the root of the repository's directory run the following command:
```
python manage.py migrate
```

# Execution
To start a local web service, run the following command from the reveal_site directory:
```
python manage.py runserver --nothreading
```
A django driven webserver open only to the local system will allow viewing content in a browser.  Open a browser and access http://127.0.0.1:8000 to view the reveal data.  

Your mongo data server must be running locally for the site to load.  

In order for the fields on the form to be populated and for the site to work, data must be stored in the Reveal database.

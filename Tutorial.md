Interested in trying out WebCore? This tutorial will step you through the process of getting started with a simple one-function application, then walk you through the process of evolving your application to make use of templates, custom views, database connectivity through MongoDB, and JSON serialization. The end result will be a fully functional, if basic, wiki.

Don't worry if you've not used MongoDB or the cinje template engine before; we'll introduce the basics and show how easy web development can be.


## Getting Started

First, you'll need a copy of [Python 3](https://www.python.org/downloads/) in order to follow this guide. Getting Python itself running is beyond the scope of this documentation, but once you do and are able to successfully invoke the interpreter in a terminal we can get going. Python 2 will mostly work, but only if the code examples are adapted to the earlier language conventions.

The next thing you'll need is a place to put your project. For the sake of simplicity we'll use the virtual environment support built-in to Python 3 in order to isolate the packages we'll be installing and provide a convenient "project folder" to contain the code we'll be writing. We will assume a UNIX-like computer for now, but you Windows users should be able to follow along without too much difficulty; let us know how you go!

Opening a terminal, which should place you in the "home" (`~`) folder associated with your user account, let's make sure we have a place for projects in general then tell Python to create a new environment within, and “source” folder for our own code:

```
mkdir -p Projects
python3 -m venv Projects/wiki
mkdir Projects/wiki/src
```

Now each time you wish to begin working on this project in a new terminal session, you'll want to "activate" the environment in order to update your shell's `PATH` and set `PYTHONHOME` and friends to inform Python of where environment-installed packages are. Enter the project directory Python just created and "source" the activation script for your shell. The default will work in most cases:

```
cd Projects/wiki
. bin/activate
```

Now that we have a project we can install packages into, let's get the package manager updated and WebCore installed. The following will install the current version of WebCore and enable installation of a default set of development dependencies; packages useful in development that are less useful in production. Also installed are the [cinje](https://github.com/marrow/cinje/) template engine and the [Python MongoDB driver](https://github.com/mongodb/mongo-python-driver) which we'll use a little later.

```
pip install -U setuptools pip
pip install "WebCore[development]" cinje pymongo
```

The quotes are needed because of the square brackets, which most shells will attempt to interpret as an expansion (like a wildcard), which won't work. What might seem to be "a lot" of packages will have been installed.  The highlights include:

* [WebOb](http://docs.webob.org) which WebCore uses to provide `context.request` and `context.response` WSGI helpers, as well as the library implementing HTTP status code exceptions. Its documentation will be generally useful to keep handy.

* [Backlash](https://github.com/TurboGears/backlash), a web-based interactive debugger and REPL shell.

* [Ipython](http://ipython.org) and [Ptpython](https://github.com/jonathanslenders/ptpython) improved terminal REPL shells. To use them together, start your REPL by running `ptipython` instead of just `python`.

* [pudb](https://pypi.python.org/pypi/pudb/) which provides a full-screen console-based visual debugger, similar in styling to the debugger present in Borland IDEs under DOS. Where Backlash lets you find out what happened when something has already gone wrong, pudb lets you find out what your code is doing by stepping through it, setting break points, etc.

* Testing tools including the [pytest](http://pytest.org) runner, [pyflakes](https://pypi.python.org/pypi/pyflakes) static analyzer / "linting" tool, and [coverage](https://bitbucket.org/ned/coveragepy) calculator letting you know if all of your code is tested.

We'll touch on or use each of these as we go... and we're ready to begin!


## Runner Creation

The entry point of WebCore is its `Application` class; it conducts the orchestra that is your application. You instantiate this class to configure the framework, and it is called by the web server to service each request. It speaks Python's [Web Server Gateway Interface](https://www.python.org/dev/peps/pep-3333/) protocol as an application allowing applications you develop to leverage the large existing ecosystem of severs and server bridges. WebCore's self-organizing extension architecture can manage and integrate WSGI "middleware" components, and you can even embed other WSGI applications, too.

So, we're going to need an Application instance. Create a new file in the `src` folder within the environment, name it `run.py`, and populate it like this:

```python
# Get a reference to the Application class.
from web.core import Application

# This is our WSGI application instance.
app = Application("Hi.")

# If we're run as the "main script", serve our application over HTTP.
if __name__ == "__main__":
	app.serve('waitress')
```

The above is basically the long-form version of the minimal example from the README splitting the process into three clear steps: import, instantiate, serve. Currently we pass in `"Hi."` as our "website root", but we'll expand on this in the next section. For now, save the file out and run it in a shell:

```
python run.py
```

This will invoke the Python interpreter from our project environment and execute the above script. The resulting output should read something like:

```
serving on http://127.0.0.1:8080
```

Now you can [open that link up](http://127.0.01:8080) in a browser and see your first live application saying hello. Before adding much to this file, however, we need to decide on how to structure it.


## Project Organization

Small utility apps might be able to get away with storing all their code in a single file, but if you ever plan on coming back to your code to update it later it’s a substantially better idea to structure your code into logical components. A basic wiki, luckily, has very few components.





## Controllers

## Templates

## Persisting Data

## Writing Tests

### Unit Tests

### Integration Tests

## Packaging

## Deployment

Interested in trying out WebCore? This tutorial will step you through the process of getting started with a simple one-function application, then walk you through the process of evolving your application to make use of templates, custom views, database connectivity through MongoDB, and JSON serialization. The end result will be a fully functional, if basic, wiki.


## Getting Started

First, you'll need a copy of [Python 3](https://www.python.org/downloads/) in order to follow this guide. Getting Python itself running is beyond the scope of this documentation, but once you do and are able to successfully invoke the interpreter in a terminal we can get going.

The next thing you'll need is a place to put your project. For the sake of simplicity we'll use the virtual environment support built-in to Python 3 in order to isolate the packages we'll be installing and provide a convenient "project folder" to contain the code we'll be writing. We will assume a UNIX-like computer for now, but you Windows users should be able to follow along without too much difficulty; let us know how you go!

Opening a terminal, which should place you in the "home" (`~`) folder associated with your user account, let's make sure we have a place for projects in general, go there, then tell Python to create a new environment:

```
mkdir -p Projects
python3 -m venv Projects/wiki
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

We're ready to begin!


## Runner Creation

## Project Organization

## Controllers

## Templates

## Persisting Data

## Writing Tests

### Unit Tests

### Integration Tests

## Packaging

## Deployment

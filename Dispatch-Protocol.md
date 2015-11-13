One of the principal aspects of a web application framework is the process of resolving a URL to some _thing_ which can either process the request or that represents the resource at that address. This process is nearly universal, with a few primary designs:

* **Object dispatch** has been popularized by frameworks such as TurboGears, and due to its simplicity in mapping "directories" to instances, and "files" to methods, it has been adopted as the de-facto standard in WebCore. Its primary method of operation is via attribute access, and can be extended via `__getattr__` and friends. WebCore 2 makes use of this dispatcher entirely optional. Please see the [web.dispatch.object](https://github.com/marrow/web.dispatch.object) project for details. 

* **Routers** generally utilize lists or trees of regular expressions to directly match routes to endpoints. This is the standard for frameworks such as Pylons, Flask, and Django. These routers act as registries of known endpoints, allowing for bidirectional lookup. Most frameworks, including every PHP framework the author has investigated that doesn't use C code and the aforementioned Python ones, utilize _O(routes)_ worst-case complexity routers (returning a 404 after matching no routes), and some even iterate all routes regardless of success. WebCore 2 offers a *highly* efficient tree-based _O(depth)_ best- _and_ worst-case router implementation in the [web.dispatch.route](https://github.com/marrow/web.dispatch.route) package. 

* **Traversal** descends through mappings (dictionaries in Python) looking up each path element via dictionary `__getitem__` access. This is a principal dispatcher provided by the Pyramid framework. We have an implementation of [the process](http://docs.pylonsproject.org/projects/pyramid/en/1.4-branch/narr/traversal.html) in the [web.dispatch.traversal](https://github.com/marrow/web.dispatch.traversal) package. 

In order to provide a uniform interface for the consumption of paths in "processed parts", as well as to allow for the easy migration from one dispatch method to another as descent progresses, this page serves as documentation for both the dispatcher event producer and framework consumer sides of a simple protocol:

# Design Goals

* **Reduce recursion.** Deep call stacks make stack traces harder to parse at a glance and increases memory pressure. It's also entirely unnecessary. 

* **Simplify frameworks.** Many frameworks reimplement these processes; they are a form of lowest common denominator. Such development effort would be more efficiently spent on a common implementation, similar to the extraction of request/response objects and HTTP status code exceptions in [WebOb](http://docs.webob.org).

* **Alternate uses.** Web-based dispatch is only one possible use of these. They can, in theory, be used to traverse any object, dictionary-alike, or look up any registered object against a UNIX-like path.

* **Rapid development cycle.** Isolation of individual methods into their own packages allows for feature addition, testing, and debugging on different timescales than full framework releases.


# Dispatch Event Producers

Dispatchers are callable objects (such as functions, or classes implementing `__call__`) that:

* **Must** accept only two required, positional arguments: 

	* The object to begin dispatch on. For some configurations, this may be `None`. 

	* A deque of remaining path elements. Leading slashes are stripped prior to split to eliminate an empty string from leading. 

* **Must** return an iterable of tuples described in the [Dispatch Events](#dispatch-events) section.

* **May** be a generator function. The `yield` and `yield from` syntaxes are pretty, efficient, and offer up some interesting possibilities for dispatch middleware / meta-dispatchers.

The basic specification for a callable conforming to the Dispatch protocol would look like:

```python
def terminus(obj, path):
	return []
```

Dispatchers are encouraged to be implemented as a class:

```python
class Terminus:
	def __init__(self):
		pass  # You would implement a configuration step here.
	
	def __call__(self, obj, path):
		return []
```

Your dispatcher may be utilized by framework consumers through direct instantiation, [plugin registration](#plugin-registration), and [application configuration](#application-configuration).
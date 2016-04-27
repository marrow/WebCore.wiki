## Introduction

There's a strong tendency in the Python community to completely divorce Python 2 and Python 3. Proponents of such separation typically call them "different languages", and frown on code compatible with both, using the term "polyglot" as if the word were laced with poison. As if such compatibility is akin to writing code that is both Perl and Ruby at the same time. While we do not suggest applications developed using WebCore attempt cross-version compatibility, WebCore and all Marrow-supplied components should offer compatibility with both where possible.

The Python 3000 project, which organized what would become Python 3, admittedly made a few mistakes. Some have been corrected in later versions (such as adding `__qualname__` in 3.3), others require a little understanding to adjust for to this day. The only potentially "breaking" changes are changes to the syntax of the language; everything else is just code that can be polyfilled, back-ported, etc. To ease in compatibility, tools such as `2to3` were created which machine translate your code from one version's expectations to the other's.

But now you have two copies of your code. A user contributes a patch to one version, and either you machine translate again, or figure out how to get the patch out of the translated version and into the original, clearly sub-optimal.

Then `six` was written. It's a package that encourages you not to depend on it as a package, but rather to embed a snapshot copy of it within your own library. Installing a package with complex dependencies may install a few dozen copies of `six`, each embedded in a separate place. This doesn't sound optimal, either, but it gets worse.

[Six is crazy.](https://bitbucket.org/gutworth/six/src/2c12cd64ff0c7797bb30b0d466e902f7ecd6e562/six.py?fileviewer=file-view-default#six.py-164)

It's also 30KB of code that tries to handle every possible difference it can, regardless of your own library using all, or none of it. If WebCore included it, six alone would account for a third of the entire size of the `web.core` package.


## Basic Code Portability

* Target Python 2.7 or above. Earlier versions did not include some of the syntax compatibility that will be needed.

* Forget that the `.keys()` method of dictionaries exists. Instead, iterate dictionaries directly.

* Add a `compat.py` module to your package to contain any version adaption code you will eventually need. These are internal in Marrow packages, and shouldn't be relied on cross-package except where explicitly stated. This file represents the package's specific compatibility needs.

* Two relevant `__future__` imports should be added to the top of source files, but only where needed: strings in a module with the `unicode_literals` import default to Unicode, eliminating the `u""` Unicode literal prefix and adding the Python 3-compatible `b""` binary string prefix. In general, `print` use should be avoided in favour of logging, but where needed, the `print_function` import will adapt Python 2 to Python 3 `print()` call conventions.

A few other minor conventions have changed, please see the respective section below.


## Compatibility Module

This module is where most runtime-dependant adaption code should go; import adaption, type mapping, etc. The WebCore compatibility module defines several consistent symbols for re-use, but if you did not wish to depend on these they would be defined as:

```python
import sys

py3 = sys.version_info > (3, )
pypy = hasattr(sys, 'pypy_version_info')

if py3:
	native = str
	unicode = str
	str = bytes
	basestring = unicode
else:
	native = str
	unicode = unicode
	str = str
	basestring = basestring
```

This adjusts for Python 2 and Python 3 naming differences for these basic types, standardizing on Python 2 conventions.  (Where `str` is binary, `unicode` is Unicode text.)  It also provides a `native` label for the default "stringy type" in each runtime (binary on Python 2, Unicode on Python 3) and a `basestring` value identifying the interoperable string types.


## Classes

Python 3 offers a shortened syntax for class definition where only `object` is the parent class; you can omit it. In Python 2 this has a very different meaning, and should not be used. Thus: always include an explicit subclass declaration.

Meta-classes are more thorny. The syntax is sufficiently different to make code compatible with one incompatible with another. Fortunately, all of that is just syntactic sugar and not critical to the use of a meta-class at all!

As can be seen in the [marrow.schema](https://github.com/marrow/schema/blob/develop/marrow/schema/meta.py?ts=4) package, the easiest way to make use of a meta-class is to construct a mix-in version of it with one line of code:

```python
Element = ElementMeta("Element", (object, ), dict())
```

Now to use the `ElementMeta` meta-class, just subclass `Element`.  Lastly is the issue of calling code from parent classes. Python uses a diamond inheritance pattern and rigorously proven linearization method to eliminate ambiguity and allow for some really interesting uses. Python 3 pure code can simply use the `super()` shortcut, calling the appropriate method on the result of that call, but Python 2 code is slightly more verbose: `super(ClassName, self)` — Python 3 continues to support this syntax, so use it.


## Unicode

As mentioned, adding `from __future__ import unicode_literals` as the first import in a source file will make Python 2 and Python 3 behave the same when interpreting string literals. This is a start. The naming standardization in our `compat.py` module allows us to import the names from there and eliminate that difference from our code. Lastly, Python classes feature "magic methods" relating to strings.

Where applicable (i.e. the class intends to offer string-like behaviour) define the following:

```python
from __future__ import unicode_literals

from .compat import unicode

class SomeObject(object):
	def __init__(self, encoding='utf-8'):
		self.encoding = encoding
	
	def __repr__(self):
		return "{}(encoding={!r})".format(self.__class__.__name__, self.encoding)
	
	def __bytes__(self):
		return unicode(self).encode(self.encoding)
	
	def __unicode__(self):
		return "I'm a {}".format(self.__class__.__name__)
	
	if py3:
		__str__ = __unicode__
	else:
		__str__ = __bytes__
```

Unlike other suggestions which place the `if py3` conditional within a `__str__` method, testing the condition on each call (despite the fact the interpreter can't possibly change version between individual calls), this more efficient version conditionally defines the method in the first place.  It won't make sense for all objects to have a `__bytes__` method, though any object allowing binary representation **must** accept an encoding, defaulting to `utf-8`.

A "gotcha" here is that the `__repr__` is returning unicode strings. On Python 2 it is very, very important to make sure the result is ASCII-safe, i.e. doesn't contain extended characters. This illustrates the reason for the explicit `{!r}` "programmers' representation" (`repr`) formatting.
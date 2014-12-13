## Extracting startup code.

Often you'll want to use some custom short-hand, or you have begun noticing a buildup in your root controller's ``__init__`` and think, boy, this sure is ugly.  Well, here's a solution:

```python
from web.core import Controller as BaseController, HTTPMethod as BaseHTTPMethod


class ControllerCommon(object):
    def __after__(self, result, *args, **kw):
        # Handy little helper.  If you return a dict now, *bam*, it's JSON.
        if isinstance(result, dict):
            return ('json:', result)
        
        return result


# Pass the goodies down to standard controllers.
class Controller(ControllerCommon, BaseController):
    pass


# Then HTTPMethod.
class HTTPMethod(ControllerCommon, BaseHTTPMethod):
    pass


# External startup code.
class RootController(Controller):
    def __init__(self):
        """Perform some startup work, like configuring the mail interface."""
        super(RootController, self).__init__()
        
        # Register the WebAssets compiler.
        web.core.namespace['web']['assets'] = WebAssets(web.core.config)
```

---

## Supplying Mako Defaults

[This does work integrated, of course, so is useful regardless of project size.]

Extending the above, add this to ControllerCommon's ``__after__`` implementation, before the final ``return``:

```python
if isinstance(result, tuple):
    if len(result) == 2:
        if ':' not in result[0]:
            return result[0], result[1], RootController._mako_defaults
        
        if result[0] == 'json:':
            return result[0], result[1], RootController._json_defaults
```

Remember to change the "return" for JSON above this snippet to ``result = `` instead.  Then, in ``RootController.__init__``:

```python
RootController._mako_defaults = dict(
        format_exceptions = boolean(config.get('web.templating.debug', False)),
        # Replace with your own favourite imports.
        imports = ['from rita.util.filter import cdata'],
        future_imports = ['unicode_literals'],  # And custom future imports, if desired.
        input_encoding = 'utf-8',  # Explicit is better than implicit.
        # Where do compiled templates go?
        module_directory = config.get('web.templating.cache', None),
    )

debug = boolean(config.get('web.templating.pretty', False))
RootController._json_defaults = dict(
        sort_keys = True,
        separators = (',', ': ') if debug else (',', ':'),
        indent = 4 if debug else None
    )
```
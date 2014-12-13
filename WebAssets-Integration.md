There are several ways to integrate WebAssets, this is one.

In your root controller's ``__init__`` do:

```python
import web.core
from project.util.assets import WebAssets

web.core.namespace['web']['assets'] = WebAssets(web.core.config)
```

In your Mako templates, do something like:

```mako
% for url in web.assets.assets('css.core'):
<link href="${url}" rel="stylesheet">
% endfor
```

And:

```mako
% for url in web.assets.assets('js.core'):
<script src="${url}" encoding="utf-8"></script>
% endfor
```

Configure it in your INI like this:

```ini
# Remove comments before use.
web.static = True  # False in production, you want Nginx serving these files.
web.static.path = %(here)s/rita/public  # Can auto-detect.
web.static.url = /  # Where do static files get mapped to?
web.static.debug = True  # Will raise exceptions if things like lessc fail to run.
web.static.auto = True  # Automatically generate new files.  No if you use a CDN.
web.static.expire = True
web.static.versions = timestamp
web.static.cache = %(here)s/rita/public/_cache  # WebAssets cache
web.static.compiled = _static  # Files served from here.
```

And have this handy ``assets.py`` module somewhere:

```python
# encoding: utf-8

from os.path import join

from webassets import Bundle
from webassets.env import Environment

from marrow.util.bunch import Bunch
from marrow.util.convert import boolean


class WebAssets(object):
    def __init__(self, config, prefix='web.static'):
        kwargs = {}
        
        self.config = config = Bunch.partial(prefix, config)
        
        kwargs['debug'] = boolean(config.get('debug', False))
        kwargs['auto_build'] = boolean(config.get('auto', False))
        kwargs['url_expire'] = boolean(config.get('expire', True))
        kwargs['versions'] = config.get('versions', 'timestamp')
        kwargs['cache'] = config.get('cache', True)
        
        self.env = Environment(config.path, config.url, **kwargs)
        self.register_core_groups()
    
    def assets(self, *args, **kw):
        parts = []
        
        for arg in args:
            try:
                parts.append(self.env[arg])
            except KeyError:
                parts.append(arg)
        
        if 'output' in kw:
            kw['output'] = join(self.config.compiled, kw['output'])
        
        bundle = Bundle(env=self.env, *parts, **kw)
        return bundle.urls()
    
    def css(self, *args, **kw):
        if 'output' in kw:
            kw['output'] = join('css', kw['output'])
        
        if 'filters' in kw:
            kw['filters'] = kw['filters'] + ',cssmin'
        else:
            kw['filters'] = 'cssmin'
        
        return self.assets(*args, **kw)
    
    def less(self, *args, **kw):
        if 'filters' in kw:
            kw['filters'] = 'less,' + kw['filters']
        else:
            kw['filters'] = 'less'
        
        return self.css(*args, **kw)
    
    def js(self, *args, **kw):
        if 'output' in kw:
            kw['output'] = join('js', kw['output'])
        
        if 'filters' in kw:
            kw['filters'] = kw['filters'] + ',rjsmin'
        else:
            kw['filters'] = 'rjsmin'
        
        return self.assets(*args, **kw)
    
    def register_core_groups(self):
        def less(where, *args, **kw):
            return Bundle(*["css/{0}/{1}.less".format(where, i) for i in args], filters='less', **kw)
        
        def css(where, *args, **kw):
            return Bundle(*["css/{0}/{1}.css".format(where, i) for i in args], **kw)
        
        def js(where, *args, **kw):
            return Bundle(*["js/{0}/{1}.js".format(where, i) for i in args], **kw)
        
        # Could load from YAML or something, I guess.  ;)
        self.env.register('css.core', Bundle(
                css('vendor',
                        'bootstrap',
                        'bootstrap-responsive',
                        'jquery-ui-1.8.21.custom',
                        'jquery.gritter',
                        'font-awesome',
                        'glyphicons',
                        'halflings',
                        'bootstrap-tour',
                        
                        filters = 'cssmin'
                    ),
                
                less('theme',
                        'base',
                        'base-responsive',
                        
                        depends = 'css/**/*.less',
                        output = '_static/css/base.css'
                    ),
                
                output = '_static/css/core.css'
            ))
        
        self.env.register('css.form', Bundle(
                css('vendor',
                        'fullcalendar',
                        'chosen',
                        'uniform.default',
                        'jquery.cleditor',
                    ),
                
                output = '_static/css/form.css'
            ))
        
        # This is complicated because some of this JS is already minified...
        self.env.register('js.core', Bundle(
                js('vendor', 'modernizr', filters='rjsmin'),
                
                js('vendor',
                        'jquery-1.10.2.min',
                        'jquery-migrate-1.0.0.min',
                        'jquery-ui-1.10.0.custom.min',
                        'jquery.gritter.min',
                        'jquery.sparkline.min',
                    ),
                
                js('vendor',
                        'jquery.ui.touch-punch',
                        'jquery.placeholder',
                        'respond',
                        'jquery.timeago',
                        'jquery.cookie',
                        'bootstrap',
                        'bootstrap-tour',
                        
                        filters = 'rjsmin'
                    ),
                
                js('local',
                        'core',
                        'changedelay',
                        'custom',
                        
                        filters = 'rjsmin'
                    ),
                
                output = '_static/js/core.js'
            ))
        
        self.env.register('js.graph', Bundle(
                js('vendor',
                        'excanvas',
                        'jquery.flot',
                        'jquery.flot.pie',
                        'jquery.flot.stack',
                        'jquery.flot.resize',
                        'jquery.flot.time',
                        'jquery.flot.selection',
                        
                        filters = 'rjsmin'
                    ),
                
                js('vendor',
                        'gauge.min',
                        'jquery.sparkline.min',
                        'raphael.2.1.0.min'
                    ),
                
                output = '_static/js/graph.js'
            ))
        
        self.env.register('js.form', Bundle(
                js('vendor',
                        'jquery.chosen.min',
                        'jquery.uniform.min',
                        'jquery.cleditor.min',
                        'fullcalendar.min',
                        'jquery.dataTables.min',
                    ),
                js('local', 'form'),
                
                output = '_static/js/form.js'
            ))
```
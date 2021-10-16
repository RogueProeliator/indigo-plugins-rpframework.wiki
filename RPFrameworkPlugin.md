The first step is to inherit your primary plugin from RPFrameworkPlugin, which provides most of the base functionality for the framework. In your *plugin.py* file, change the main class to:
```
class Plugin(RPFramework.RPFrameworkPlugin.RPFrameworkPlugin):
```

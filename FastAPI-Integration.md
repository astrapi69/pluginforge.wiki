# FastAPI Integration

PluginForge can mount plugin routes onto a FastAPI application. This is an optional feature - install with:

```bash
pip install pluginforge[fastapi]
```

## Mounting Routes

```python
from fastapi import FastAPI
from pluginforge import PluginManager

app = FastAPI()
pm = PluginManager("config/app.yaml")
pm.discover_plugins()
pm.mount_routes(app)
```

## Plugin Routes

Plugins provide routes by overriding `get_routes()`:

```python
from fastapi import APIRouter
from pluginforge import BasePlugin

class HelloPlugin(BasePlugin):
    name = "hello"

    def get_routes(self) -> list:
        router = APIRouter()

        @router.get("/greet")
        def greet():
            greeting = self.config.get("greeting", "Hello")
            return {"message": greeting}

        @router.get("/info")
        def info():
            return {"plugin": self.name, "version": self.version}

        return [router]
```

## Route Prefix

Each plugin's routes are mounted under `/api/plugins/{plugin_name}/`:

```
GET /api/plugins/hello/greet  -> HelloPlugin.greet()
GET /api/plugins/hello/info   -> HelloPlugin.info()
```

## Error Handling

- If `fastapi` is not installed, `mount_routes()` raises `ImportError` with installation instructions
- If the `app` argument is not a FastAPI instance, raises `TypeError`
- Plugins that return empty routes from `get_routes()` are silently skipped

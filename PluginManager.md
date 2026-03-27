# PluginManager

`PluginManager` is the central class that orchestrates configuration, discovery, lifecycle, and hooks.

## Constructor

```python
PluginManager(config_path: str = "config/app.yaml")
```

On creation, the manager:
1. Loads the app config from `config_path`
2. Creates a pluggy.PluginManager with the `entry_point_group` from config
3. Initializes the lifecycle tracker
4. Initializes i18n with the `default_language` from config

## Methods

### Config

#### `get_app_config() -> dict`
Returns the loaded application configuration.

#### `get_plugin_config(plugin_name: str) -> dict`
Loads and returns the config for a specific plugin from `config/plugins/{name}.yaml`.

### Discovery and Registration

#### `discover_plugins() -> None`
Full automatic pipeline:
1. Load plugins from entry points
2. Filter by enabled/disabled config
3. Check and skip plugins with missing dependencies
4. Topologically sort by dependencies
5. Init and activate each plugin

```python
pm = PluginManager("config/app.yaml")
pm.discover_plugins()
```

#### `register_plugins(plugin_classes: list[type[BasePlugin]]) -> None`
Register plugin classes directly without entry point discovery. Useful for testing or programmatic registration. Applies the same filtering, dependency checking, and lifecycle as `discover_plugins()`.

```python
pm.register_plugins([HelloPlugin, ExportPlugin])
```

### Lifecycle

#### `activate_plugin(name: str) -> None`
Activate a specific initialized plugin by name.

#### `deactivate_plugin(name: str) -> None`
Deactivate a specific active plugin by name.

#### `deactivate_all() -> None`
Deactivate all active plugins in reverse activation order (LIFO).

#### `get_plugin(name: str) -> BasePlugin | None`
Get a plugin instance by name. Returns `None` if not found.

#### `get_active_plugins() -> list[BasePlugin]`
Return all currently active plugins.

### Hooks

#### `register_hookspecs(spec_module: object) -> None`
Register hook specifications from a module containing `@hookspec`-decorated functions.

```python
pm.register_hookspecs(my_hookspecs)
```

#### `call_hook(hook_name: str, **kwargs) -> list`
Call a named hook on all registered plugins. Returns a list of results. Logs a warning if the hook is not found.

```python
results = pm.call_hook("on_document_save", document=doc)
```

### FastAPI Integration

#### `mount_routes(app: FastAPI) -> None`
Mount routes from all active plugins onto a FastAPI application. Requires `fastapi` to be installed.

```python
from fastapi import FastAPI

app = FastAPI()
pm.mount_routes(app)
```

### i18n

#### `get_text(key: str, lang: str | None = None) -> str`
Get an internationalized string by dot-notation key. Falls back to default language if not found.

```python
pm.get_text("common.save", "de")  # "Speichern"
```

### Alembic Integration

#### `collect_migrations() -> dict[str, str]`
Collect Alembic migration directories from all active plugins. Returns a dict mapping plugin name to directory path.

## Complete Usage

```python
from pluginforge import PluginManager

# Setup
pm = PluginManager("config/app.yaml")
pm.register_hookspecs(my_hooks)
pm.discover_plugins()

# Use hooks
results = pm.call_hook("on_startup")

# i18n
title = pm.get_text("app.title", "de")

# FastAPI (optional)
from fastapi import FastAPI
app = FastAPI()
pm.mount_routes(app)

# Shutdown
pm.deactivate_all()
```

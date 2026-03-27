# Lifecycle

PluginForge manages plugin lifecycle through three phases: **init**, **activate**, and **deactivate**.

## State Machine

```
[Discovered] --> init() --> [Initialized] --> activate() --> [Active]
                                                                |
                                                     deactivate() / reload_plugin()
                                                                |
                                                                v
                                                          [Deactivated]
```

## Phases

### Init

`plugin.init(app_config, plugin_config)` is called first. The plugin receives both the global app config and its own plugin-specific config. After init, the plugin is tracked as "initialized" but not yet "active".

If `init()` raises an exception, the plugin is skipped and the error is logged.

If the plugin defines a `config_schema`, the config is validated after `init()`. Wrong types cause the plugin to be skipped (see [BasePlugin - Config Schema](BasePlugin#config-schema-validation)).

### Pre-Activate Check

If a `pre_activate` callback is configured on the PluginManager, it is called before activation. If it returns `False`, the plugin is skipped. This is the hook point for license checks, permission validation, etc.

```python
def check_license(plugin, config):
    return has_valid_license(plugin.name)

pm = PluginManager("config/app.yaml", pre_activate=check_license)
```

### Activate

`plugin.activate()` is called after successful init and pre-activate check. This is where plugins should start services, open connections, or register resources. After activation, the plugin is registered with pluggy and its hooks become callable.

If `activate()` raises an exception, the plugin is unregistered from pluggy.

### Deactivate

`plugin.deactivate()` is called during shutdown. Plugins should release resources here. `deactivate_all()` processes plugins in reverse activation order (LIFO), so dependencies are deactivated after the plugins that depend on them.

Deactivation also unregisters the plugin from pluggy, so its `@hookimpl` methods are no longer called.

## Hot-Reload

`reload_plugin(name)` performs a full cycle: deactivate, re-import the plugin module from disk, re-instantiate, init, and activate. Code changes take effect without restarting the application.

```python
pm.reload_plugin("export")
```

## Error Handling

Each lifecycle phase is wrapped in error handling:

| Phase | On Error |
|-------|----------|
| `init()` | Plugin skipped, error logged, reported in `get_load_errors()` |
| `config_schema` | Plugin skipped, error logged, reported in `get_load_errors()` |
| `pre_activate` | Plugin skipped, reported in `get_load_errors()` |
| `activate()` | Plugin unregistered from pluggy, error logged, reported in `get_load_errors()` |
| `deactivate()` | Error logged, continues with remaining plugins |

Errors in one plugin never prevent other plugins from being processed. Use `pm.get_load_errors()` to query what failed and why.

## PluginLifecycle Class

The `PluginLifecycle` class tracks state internally:

```python
lifecycle = PluginLifecycle()

# Init
lifecycle.init_plugin(plugin, app_config, plugin_config)  # -> bool

# Activate
lifecycle.activate_plugin(plugin)   # -> bool

# Query
lifecycle.is_active("export")       # -> bool
lifecycle.get_plugin("export")      # -> BasePlugin | None
lifecycle.get_active_plugins()      # -> list[BasePlugin]

# Deactivate
lifecycle.deactivate_plugin(plugin) # -> bool
lifecycle.deactivate_all()          # reverse order

# Remove (used during hot-reload)
lifecycle.remove_plugin("export")   # clears all tracking
```

All methods return `bool` to indicate success or failure.

## Typical Flow

```python
pm = PluginManager("config/app.yaml")
pm.discover_plugins()       # init + activate all discovered plugins

# ... application runs ...

pm.reload_plugin("export")  # hot-reload during development

# ... application continues ...

pm.deactivate_all()         # deactivate in reverse order
```

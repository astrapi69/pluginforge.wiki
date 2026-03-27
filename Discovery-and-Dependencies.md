# Discovery and Dependencies

## Entry Point Discovery

PluginForge discovers plugins via Python [entry points](https://packaging.python.org/en/latest/specifications/entry-points/). This allows third-party packages to register plugins that are automatically found when installed.

### Registering a Plugin as Entry Point

In the plugin package's `pyproject.toml`:

```toml
[project.entry-points."myapp.plugins"]
export = "myapp_export.plugin:ExportPlugin"
analytics = "myapp_analytics.plugin:AnalyticsPlugin"
```

The entry point group (e.g. `"myapp.plugins"`) must match the `entry_point_group` in your app config.

### Discovery Process

```
1. Load entry points from the configured group
2. Filter by enabled/disabled lists
3. Check for missing dependencies
4. Topologically sort by depends_on
5. Init and activate in order
```

### Direct Registration (without Entry Points)

For testing or when plugins are part of the same codebase:

```python
pm.register_plugins([HelloPlugin, ExportPlugin])
```

This applies the same filtering and dependency resolution as `discover_plugins()`.

## Dependency Resolution

Plugins can declare dependencies on other plugins via `depends_on`:

```python
class ExportPlugin(BasePlugin):
    name = "export"
    depends_on = ["storage", "templates"]
```

### Topological Sorting

Dependencies are resolved using topological sorting (depth-first search):

```python
# Input
{"a": ["b"], "b": [], "c": ["a", "b"]}

# Output (load order)
["b", "a", "c"]
```

Plugins are loaded after all their dependencies.

### Missing Dependencies

If a dependency is not available (not installed or disabled), the dependent plugin is skipped with a warning:

```
WARNING - Plugin 'export' has missing dependencies ['storage'], skipping
```

### Circular Dependencies

Circular dependencies raise a `CircularDependencyError`:

```python
from pluginforge import CircularDependencyError

# Plugin A depends on B, Plugin B depends on A
# -> CircularDependencyError: Circular dependency detected involving plugin 'a'
```

## API

### `discover_entry_points(group: str) -> dict[str, type[BasePlugin]]`
Load plugin classes from entry points.

### `filter_plugins(plugins, enabled, disabled) -> dict`
Filter plugins by enabled/disabled lists.

### `resolve_dependencies(plugins) -> list[str]`
Topologically sort plugins. Raises `CircularDependencyError` on cycles.

### `check_missing_dependencies(plugins) -> dict[str, list[str]]`
Returns a dict mapping plugin names to their missing dependency names.

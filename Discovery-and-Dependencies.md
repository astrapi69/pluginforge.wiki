# Discovery and Dependencies

## Entry-point discovery

PluginForge discovers plugins via Python [entry points](https://packaging.python.org/en/latest/specifications/entry-points/). This allows third-party packages to register plugins that are automatically found when installed.

### Registering a plugin as entry point

In the plugin package's `pyproject.toml`:

```toml
[project.entry-points."myapp.plugins"]
export = "myapp_export.plugin:ExportPlugin"
analytics = "myapp_analytics.plugin:AnalyticsPlugin"
```

The entry point group (e.g. `"myapp.plugins"`) must match the `entry_point_group` in your app config. Plugin authors register under their target host's group; the host configures its group in `app.yaml`. Since v0.7.0, plugins can additionally declare `target_application` to make their host claim explicit; see [BasePlugin#application-identity-v070](BasePlugin#application-identity-v070).

### Discovery process

High-level overview:

```
1. Load entry points from the configured group
2. Filter by enabled/disabled lists
3. Activation pipeline (identity, version, dependency, init, pre_activate, activate)
```

For the full activation pipeline with all gating phases, see [Lifecycle](Lifecycle#phases).

### Direct registration (without entry points)

For testing or when plugins are part of the same codebase:

```python
result = pm.register_plugins([HelloPlugin, ExportPlugin])
```

Same filtering and dependency resolution as `discover_plugins()`. Returns the same `DiscoveryResult` type.

## DiscoveryResult *(v0.6.0)*

Both `discover_plugins()` and `register_plugins()` return a `DiscoveryResult`:

```python
result = pm.discover_plugins()

result.activated         # list[str] - names that activated successfully
result.states            # dict[str, PluginState] - per-plugin state, including filtered ones
result.errors            # list[PluginError] - structured errors and warnings

result.by_filter_reason("dependency_unmet")  # list[str]
result.filtered_out()                         # {name: filter_reason}
```

Consumers iterating `result.errors` should filter by `severity` since v0.7.0: the list contains both `severity="error"` (filtered) and `severity="warning"` (recorded but plugin activated) entries. **(v0.9.0 update)** The v0.7.0 identity-deprecation warning has been retired; identity-related entries are now `severity="error"` only. Warning entries from other phases (e.g. `api_version` mismatch with default `api_version_severity="warning"`) continue to appear.

### FilterReason values

`FilterReason` is a `Literal` with the following values:

| Value | When it fires |
|-------|--------------|
| `not_discovered` | Plugin name appears in `enabled` config but no entry point provides it |
| `not_enabled` | `enabled` list is set and does not contain this plugin |
| `disabled` | `disabled` list contains this plugin |
| `wrong_application` *(v0.7.0)* | Plugin `target_application` mismatches host `app_id` |
| `missing_target_application` *(v0.9.0)* | Plugin has not declared `target_application` and host has declared `app_id`. Was a deprecation warning in v0.7.0/v0.8.0; v0.9.0 converted to a hard filter. |
| `incompatible_api_version` | `api_version_severity="error"` and mismatch |
| `incompatible_app_version` | `app_version_severity="error"` and `app_version < min_app_version` |
| `dependency_unmet` | Plugin in `depends_on` is not in the active set |
| `pre_activate_rejected` | `pre_activate` callback returned `False` |
| `load_failed` | Init / pre_activate / activate raised |

`ErrorPhase` (on `PluginError.phase`) identifies which lifecycle phase emitted the error: `discovery`, `identity_check` *(v0.7.0)*, `version_check`, `dependency_check`, `pre_activate`, `activation`, `config_refresh`.

For the full taxonomy and design rationale, see:

- [docs/design/v0.6.0-plugin-lifecycle.md](https://github.com/astrapi69/pluginforge/blob/main/docs/design/v0.6.0-plugin-lifecycle.md)
- [docs/design/v0.7.0-application-identity.md](https://github.com/astrapi69/pluginforge/blob/main/docs/design/v0.7.0-application-identity.md)
- [docs/design/v0.9.0-lifecycle-visibility.md](https://github.com/astrapi69/pluginforge/blob/main/docs/design/v0.9.0-lifecycle-visibility.md)

## Dependency resolution

Plugins can declare dependencies on other plugins via `depends_on`:

```python
class ExportPlugin(BasePlugin):
    name = "export"
    depends_on = ["storage", "templates"]
```

### Topological sorting

Dependencies are resolved using topological sorting (depth-first search):

```python
# Input
{"a": ["b"], "b": [], "c": ["a", "b"]}

# Output (load order)
["b", "a", "c"]
```

Plugins are loaded after all their dependencies.

### Missing dependencies

If a dependency is not available (not installed or filtered), the dependent plugin is skipped with a structured error:

```python
result = pm.discover_plugins()

unmet = result.by_filter_reason("dependency_unmet")
# ["export"]

state = result.states["export"]
state.filter_reason          # "dependency_unmet"
state.load_error.phase       # "dependency_check"
state.load_error.user_facing_message
# "Missing dependencies: ['storage']"
```

A warning is also logged on the manager's logger for visibility. The previous flat-string entry in `get_load_errors()` is preserved for back-compat (sourced internally from the structured error).

### Circular dependencies

Circular dependencies raise a `CircularDependencyError`:

```python
from pluginforge import CircularDependencyError

# Plugin A depends on B, Plugin B depends on A
# -> CircularDependencyError: Circular dependency detected involving plugin 'a'
```

The error is raised at sort time, before any plugin in the cycle is activated.

## Rediscovery *(v0.6.0)*

`PluginManager.rediscover()` re-reads entry points after invalidating `importlib` caches, and reconciles against currently active plugins:

```python
diff = pm.rediscover()

diff.added       # newly discovered, activated this call
diff.removed     # were active, no longer discoverable (deactivated by rediscover)
diff.unchanged   # active before, still discoverable, untouched
diff.states      # PluginState for each newly-discovered name (incl. filtered)
diff.errors      # PluginErrors from this rediscover pass

# v0.10.0: parity helper with DiscoveryResult.by_filter_reason
diff.by_filter_reason("not_enabled")  # list[str] of newly-discovered plugins filtered for this reason
```

`rediscover()` does **not** reload module code for unchanged plugins; use `reload_plugin(name)` for that. See [Lifecycle#entry-point-rediscovery-v060](Lifecycle#entry-point-rediscovery-v060) for the full flow.

The `by_filter_reason` helper *(v0.10.0)* mirrors the one on `DiscoveryResult` (see above). Useful for surfaces that periodically call `rediscover()` and want to surface newly-filtered plugins by reason without iterating `diff.states.items()` by hand.

Canonical use case: a new plugin distribution is installed (`poetry install` in another shell) while the host application is running, and the host wants to pick it up without a process restart.

## API

### `discover_entry_points(group: str) -> dict[str, type[BasePlugin]]`

Load plugin classes from entry points.

### `resolve_dependencies(plugins) -> list[str]`

Topologically sort plugins. Raises `CircularDependencyError` on cycles.

### `check_missing_dependencies(plugins) -> dict[str, list[str]]`

Returns a dict mapping plugin names to their missing dependency names.

Note: the legacy `filter_plugins` helper was internal to pre-v0.6.0 versions of the discovery flow; v0.6.0 moved enabled/disabled filtering inline into the structured-result building inside `_run_discovery` on the manager, and the standalone helper is no longer used.

# Changelog

Mirror of the repo [CHANGELOG.md](https://github.com/astrapi69/pluginforge/blob/main/CHANGELOG.md) for v0.6.0 and later, with v0.4.0 and earlier kept below as historical reference. The repo CHANGELOG is the authoritative source; this page is a convenience rendering for wiki readers.

The repo CHANGELOG started at v0.6.0. v0.5.0 and earlier entries are reconstructed below from git history and the previous wiki state; for detailed v0.5.0-era content see `git log v0.5.0` in the repo and the [v0.5.0 release page](https://github.com/astrapi69/pluginforge/releases/tag/v0.5.0).

## [0.7.0] - 2026-05-19

Application identity release. Plugins can declare which host application they target; hosts can declare their own identity to validate plugin claims. See [docs/design/v0.7.0-application-identity.md](https://github.com/astrapi69/pluginforge/blob/main/docs/design/v0.7.0-application-identity.md) for the full design rationale and open questions.

### Added

- `BasePlugin.target_application: str | None = None` attribute. Plugins declare the host application identifier they target (e.g. `"bibliogon"`, `"adaptivlearner"`). `None` means "not declared."
- `PluginManager(app_id: str | None = None)` constructor parameter. Hosts declare their application identifier. When set, plugin `target_application` declarations are validated against this value.
- `FilterReason` extended with `"wrong_application"`. Plugins whose `target_application` mismatches the host's `app_id` are filtered with this reason at activation.
- `ErrorPhase` extended with `"identity_check"`. New phase for identity-related diagnostics, sibling to `version_check`.
- v0.7.0 deprecation warning path: plugins that have not declared `target_application` produce a `PluginError(phase="identity_check", severity="warning")` recorded in `DiscoveryResult.errors` and logged via `logger.warning`. Plugin still activates. The warning fires regardless of whether the host has adopted `app_id`, to nudge plugin authors during the deprecation cycle. Warning stops in v0.8.0 steady state.

### Changed

- `DiscoveryResult.errors` semantic widening: previously contained only `severity="error"` entries (every entry implied a filtered plugin). Now also contains `severity="warning"` entries from the identity deprecation path (entries do not imply filtering). Consumers iterating `result.errors` without filtering on severity should re-check their assumptions: render with `severity == "error"` to preserve previous behavior, or render warnings in a separate visual treatment. The type contract (`list[PluginError]`) is unchanged; only the operational meaning is widened.

### Migration notes

- **`DiscoveryResult.errors` semantic widening** (see Changed). New behavior may surprise consumers iterating the list without severity filtering. Adapt by filtering on `severity == "error"` for the previous error-only behavior, or by computing failure counts as `len(states) - len(activated)` rather than `len(errors)`.

- **Plugin authors:** declare `target_application` on your `BasePlugin` subclasses with the host application's identifier (e.g. `target_application = "bibliogon"`). In v0.7.0, plugins without `target_application` emit a deprecation warning but still activate. In v0.8.0, plugins without `target_application` will be filtered with `FilterReason.missing_target_application` when the host has adopted `app_id`. The v0.7.0 deprecation warning text, surfaced both in `DiscoveryResult.errors[].user_facing_message` and in the `logger.warning` log line:

  > Plugin 'X' does not declare target_application. Hosts adopting app_id in v0.8.0 or later will filter this plugin. Authors should add target_application to remain compatible with identity-aware hosts.

- **Host application owners:** pass `app_id` to `PluginManager(app_id="my-app")` to enable identity gating. Plugins whose `target_application` matches `app_id` activate normally; mismatches refuse activation with `FilterReason.wrong_application`. Without `app_id`, identity is not validated and behavior is identical to v0.6.x. This mirrors the v0.6.0 `min_app_version` / `app_version` pattern explicitly: a plugin's identity claim is enforced only when the host opts in by declaring its own identity. A host can run all of v0.6.x, v0.7.0, and v0.8.0 without ever adopting `app_id`, and continue to load plugins as it always has. Identity protection is available, not mandatory.

- Identifier format: free string, lowercase-kebab-case recommended (e.g. `bibliogon`, `acme-knowledge-base`). Reverse-domain notation and a central registry are deferred as open questions in the design doc.

## [0.6.1] - 2026-05-19

Packaging hygiene release. No API changes.

### Changed

- Migrated package metadata from `[tool.poetry]` to PEP 621 `[project]` table (name, version, description, readme, license, authors, keywords, classifiers, requires-python, dependencies). Build backend remains `poetry-core`. `[tool.poetry]` retains only Poetry-specific concerns: `packages` and `group.dev.dependencies`.
- Package metadata now includes a maintainer contact email (`aster.raptis@gmail.com`, matching the PyPI account).
- `[project.urls]` now declares five entries: Homepage, Repository, Issue Tracker, Documentation, Changelog. Previously only the `repository` URL was set via `[tool.poetry]`.

### Fixed

- Removed deprecated `License :: OSI Approved :: MIT License` classifier; license is now declared via PEP 639 `[project.license]` SPDX expression (`"MIT"`).
- `poetry check` is now warning-free. Previously emitted nine deprecation warnings about `[tool.poetry.*]` keys being replaced by PEP 621 `[project.*]`.

### Removed

- Non-functional `fastapi` and `alembic` extras declarations. These referenced dependencies that were never declared as optional, so `pip install pluginforge[fastapi]` silently installed nothing. Removed entirely; will be reintroduced properly if and when the integrations ship.

## [0.6.0] - 2026-05-19

Plugin lifecycle release. Introduces structured diagnostics, live config refresh, entry-point rediscovery, and version gating. See [docs/design/v0.6.0-plugin-lifecycle.md](https://github.com/astrapi69/pluginforge/blob/main/docs/design/v0.6.0-plugin-lifecycle.md) for the full design rationale.

### Added

- `pluginforge.state` module with new structured types: `PluginError`, `PluginState`, `DiscoveryResult`, `DiscoveryDiff`, plus the `FilterReason` and `ErrorPhase` literal type aliases.
- `PluginManager.rediscover()` re-reads entry points after invalidating `importlib` and `importlib.metadata` caches, activates newly-discovered plugins, deactivates removed ones, and leaves unchanged ones untouched. Returns a `DiscoveryDiff`.
- `PluginManager.refresh_config(new_app_config=None)` replaces the app-config snapshot and notifies each active plugin via the new `on_config_changed(old, new)` hook. With no argument, reloads `app.yaml` from disk.
- `BasePlugin.on_config_changed(old, new)` lifecycle hook (default no-op) for plugins that need to react to config changes.
- `BasePlugin.min_app_version` attribute. When the host sets `app_version` on `PluginManager`, plugins are gated against this minimum using `packaging.version.Version`.
- New `PluginManager` constructor parameters: `app_version`, `api_version_severity`, `app_version_severity`. Defaults preserve existing behaviour (`api_version_severity="warning"`) while making the new `min_app_version` check error-by-default when `app_version` is set.
- `pluginforge.utils.config_diff(old, new)` convenience helper returning `{key: (old, new)}` for top-level changed keys.
- `PluginManager.get_last_discovery_result()` returns the most recent `DiscoveryResult` (or `None` before the first call).
- `FilterReason` literal with eight values: `not_discovered`, `not_enabled`, `disabled`, `incompatible_api_version`, `incompatible_app_version`, `dependency_unmet`, `pre_activate_rejected`, `load_failed`.
- `ErrorPhase` literal with six values: `discovery`, `version_check`, `dependency_check`, `pre_activate`, `activation`, `config_refresh`.
- `packaging` (>=21.0) as a direct dependency for `Version` comparison.

### Changed

- `discover_plugins()` and `register_plugins()` now return `DiscoveryResult` instead of `None`. Existing callers that ignore the return value continue to work.
- `pre_activate` callback failures are now distinguished: returning `False` produces `filter_reason="pre_activate_rejected"` with no exception cause; raising produces `filter_reason="load_failed"` with `load_error.phase="pre_activate"` and `load_error.cause` set to the raised exception. Both paths were previously conflated as a single string in `get_load_errors()`.
- Missing `depends_on` targets now produce `filter_reason="dependency_unmet"` with a structured `PluginError`, instead of only appearing as a flat string in `get_load_errors()`.

### Migration notes

- `get_load_errors()` continues to return the same `dict[str, str]` of name to message. It is now sourced internally from `DiscoveryResult.errors`. New code should prefer `DiscoveryResult.errors` directly, along with `DiscoveryResult.states` for richer per-plugin diagnostics including filter reasons. No removal timeline is committed; see the design doc's open question Q4 for current status.
- Consumers that previously mutated `manager._app_config` directly should migrate to `manager.refresh_config(new_dict)`. In-place mutation that bypasses this method will not notify plugins via `on_config_changed` or update each plugin's `self.app_config` reference.
- Hosts that want `min_app_version` enforcement must pass `app_version="x.y.z"` to `PluginManager`. Without this argument, plugin `min_app_version` declarations are ignored (back-compat).
- Hosts that want `api_version` mismatches to gate activation (rather than warn) should pass `api_version_severity="error"`.

## v0.5.0

Documentation and quality release. Lifecycle documentation refresh, robust deactivate, plugin introspection API (`get_plugin_hooks`, `get_all_hook_names`), graceful degradation (`call_hook_safe`). For detailed content see `git log v0.4.0..v0.5.0` in the repo and the [v0.5.0 release page](https://github.com/astrapi69/pluginforge/releases/tag/v0.5.0).

---

## Historical (v0.4.0 and earlier)

The entries below were the wiki state before this page was rewritten to mirror the repo `CHANGELOG.md`. They are preserved verbatim for reference; for any content past v0.4.0, see the sections above.

## v0.4.0

- **Hot-reload**: `reload_plugin()` swaps plugins at runtime without app restart
- **Extension points**: `get_extensions(type)` queries active plugins by interface
- **Security**: path traversal prevention via plugin name validation, `InvalidPluginNameError`
- **Plugin introspection**: `get_plugin_hooks()` and `get_all_hook_names()` for debugging and UIs
- **Graceful degradation**: `call_hook_safe()` catches individual hook failures, `call_hook()` now catches exceptions
- Alembic migration paths are resolved to prevent symlink traversal
- 162 tests, 93% coverage

## v0.3.0

- **Config schema validation**: `config_schema` on BasePlugin validates config types during init
- **Plugin health checks**: `health()` on BasePlugin, `health_check()` on PluginManager
- **register_plugin()**: register single pre-instantiated plugins
- **get_load_errors()**: query which plugins failed and why (for settings UIs)
- **pre_activate callback**: `PluginManager(pre_activate=fn)` for license/permission checks
- **api_version check**: warns when plugin api_version differs from manager's
- **reload_config()**: reload app.yaml at runtime
- **deactivate unregisters hooks**: `deactivate_plugin()` and `deactivate_all()` now unregister from pluggy
- **Configurable route prefix**: `mount_routes(app, prefix="/api")` instead of hardcoded `/api/plugins/{name}/`
- **get_frontend_manifest()**: optional method on BasePlugin
- **list_available_plugins()**: list entry point names without loading
- Makefile overhaul with CI pipeline, version management, formatting, and help
- 121 tests, 93% coverage

## v0.2.0

- Bump pluggy minimum version from `^1.4.0` to `^1.5.0` (avoids breaking changes in 1.1.0/1.2.0 with new-style hook wrappers)
- Restore `app_config` on BasePlugin instance - plugins can access global application settings via `self.app_config`
- Document BasePlugin + pluggy hook integration pattern
- Overhaul Makefile with CI pipeline, version management, and help target

## v0.1.0

Initial release with:

- `BasePlugin` abstract base class with lifecycle methods
- `PluginManager` central orchestration (config, discovery, lifecycle, hooks)
- YAML configuration system (app config, per-plugin config, i18n)
- Entry point discovery for installed plugin packages
- Dependency resolution with topological sorting and circular dependency detection
- Plugin lifecycle management (init, activate, deactivate)
- Enable/disable plugins via config
- FastAPI route mounting (optional)
- Alembic migration directory collection (optional)
- Internationalization with language fallback
- 85 tests, 90% coverage

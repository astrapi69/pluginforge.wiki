# Changelog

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

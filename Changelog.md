# Changelog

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

# ddev-frankenphp-spx

[SPX PHP Profiler](https://github.com/NoiseByNorthwest/php-spx) support for projects using the [ddev-frankenphp](https://github.com/ddev/ddev-frankenphp) addon.

## Why this addon?

FrankenPHP uses **PHP-ZTS** (threadsafe PHP), which means extensions need to be added differently. Thus, the ddev-spx addon does not work. This addon installs the `php-zts-spx` package and provides commands to enable/disable the profiler as needed.

SPX provides:
- Wall time, CPU time, and memory profiling
- Built-in web UI with flame graphs
- Low overhead when disabled

## Requirements

- [ddev-frankenphp](https://github.com/ddev/ddev-frankenphp) addon (must be installed first)

## Installation

```bash
ddev add-on get ddev/ddev-frankenphp
ddev add-on get nickchomey/ddev-frankenphp-spx
ddev restart
```

## Usage

### Enable/Disable SPX

```bash
ddev spx on       # Enable SPX profiler
ddev spx off      # Disable SPX profiler
ddev spx toggle   # Toggle state
ddev spx status   # Check current status
```

SPX is disabled by default to avoid overhead. Enable it only when profiling.

### Access the Web UI

Once enabled, access the profiler by adding query parameters to any page:

```
https://your-project.ddev.site/?SPX_KEY=dev&SPX_UI_URI=/
```

The profiler will capture the request and show results in the SPX UI.

## Configuration

Default settings in `.ddev/php/spx-settings.ini`:

```ini
spx.http_enabled = 1
spx.http_key = "dev"
spx.http_ip_whitelist = "*"
```

Modify these settings and run `ddev restart` to apply changes. See the [SPX documentation](https://github.com/NoiseByNorthwest/php-spx#http-profiling) for all available options.

## Troubleshooting

**SPX not working?**
- Check status: `ddev spx status`
- Enable it: `ddev spx on`
- Verify URL includes `?SPX_KEY=dev&SPX_UI_URI=/`

**Changes not applying?**
- Run `ddev restart` after modifying config files

## Uninstallation

```bash
ddev add-on remove ddev-frankenphp-spx
ddev restart
```

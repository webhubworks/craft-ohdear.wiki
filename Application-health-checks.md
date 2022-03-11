The Oh Dear plugin comes with a couple of built-in health checks that are ready to use. Make sure you configured the health checks in the settings before you proceed. This are some of the built-in checks:

- Used Disk Space
- Available Updates
- Email Connection Settings
- Failed Queue Jobs
- Server Requirements

# Enabling built-in checks

To make use of the checks, you first have to grab the plugin config template and put it into you `config/` folder. You may use this command:

```
cp -n vendor/webhubworks/craft-ohdear/src/config.php config/ohdear.php
```

In the template you'll find a usage example of a check. Make sure to uncomment these 4 lines:

```php
use webhubworks\ohdear\health\checks\Check;

return [
//    'apiToken' => null,
//    'siteId' => null,
//    'healthCheckSecret' => null,
    'healthChecks' => [
        Check::availableUpdates()->warnWhenTotalAvailableUpdatesIsAtLeast(3),
    ],
];
```

Most checks are configurable in some way, but all options have sensible defaults. Try to use your IDE auto-completion to discover other checks and their config options. For convenience, all checks are discoverable through the `Check` class.

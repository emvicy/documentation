
# Configuration

- [Quick start](#quick-start)
- [Environment `/.env`](#Environment)
  - [MVC_ENV](#MVC_ENV)
  - [Custom .env variables](#custom-env-variables)
- [Config files, -places and reading order](#Config-files-places-and-reading-order)
  - [Emvicy config folder](#Emvicy-config-folder)
  - [Module's config folder](#Modules-config-folder)
  - [Module's environment config file](#Modules-environment-config-file)
- [Module's composer.json](#Modules-composer-json)
- [Access module config values](#Access-module-config-values)
- [Access `MVC_*` config values](#Access-MVC-config-values)
- [Appendix](#appendix)
  - [`/config/_mvc.php`](#Emvicy-config-folder-example)
  - [Example `/modules/Foo/etc/config/_mvc.php`](#Modules-config-folder-example)
  - [Example `/modules/Foo/etc/config/Foo/config/develop.php`](#Modules-environment-config-file-example)

---

<a id="quick-start"></a>
## Quick start

**Environment file**

🛈 write all private settings, accesses and passwords, as well as other secrets in the environment file: `/.env`

- see: [Environment `/.env`](#Environment)

**Config file**

🛈 configure your settings in a file in the primary module and corresponds to the environment by name, e.g.: `/modules/Foo/etc/config/Foo/config/develop.php`

- the configuration file in your primary module always has the last word, as it is read last. Settings made here overwrite all other settings made previously.
- see: [Creating a primary Module](/3.x/creating-a-module#creating-a-primary-module)
- see: [Module's environment config file](#Modules-environment-config-file)

---

<a id="Environment"></a>
## Environment `/.env`

In the root folder of your Emvicy copy you will find an `.env` file.

~~~bash
#-----------------------------------------------------
# Environment
MVC_ENV=develop

#-----------------------------------------------------
# API
apikey=12345678-1234-1234-1234-123456789012

#-----------------------------------------------------
# DB (ddev)
db.type=mysql
db.host=db
db.port=3306
db.dbname=Emvicy3x
db.username=root
db.password=root

#-----------------------------------------------------
# Email / Mailpit (ddev)
email.sHost=localhost
email.iPort=1025
email.sSecure=
email.bAuth=0
email.sUsername=null
email.sPassword=null
email.sSenderEmailAddress=noreply@example.com
~~~

<a id="MVC_ENV"></a>
**MVC_ENV**  
There the variable `MVC_ENV` declares what Environment is valid for Emvicy. You can name the value as you like - But common values are: `develop`, `test`, `production` or `live`.  

**Database Settings**  
If you want to use a Database, edit the settings for your Database in the `/.env` file as well.  
See also Chapter [/3.x/database](/3.x/database)


<a id="custom-env-variables"></a>
**Custom .env variables**  
You are free to set up any `key=value` declarations you want in that `/.env` file. 
Any `key=value` pair found in the file will be set by `putenv()` at start and you can access those variables via php's `getenv()` command.

_Example_  
~~~bash
# custom
foo=bar
~~~

_Check_  
~~~php
// string(3) "bar"
var_dump(
    getenv('foo')
);
~~~

---

<a id="Config-files-places-and-reading-order"></a>
## Config files, -places and reading order

Emvicy reads configuration in stages. `MVC_ENV` is loaded from `/.env` before
these files are read, so it selects the environment-specific file for each
module.

1. **Global configuration** <a id="Emvicy-config-folder"></a> — PHP files in
   `/config/` are loaded first in alphabetical filename order. These settings
   are shared by all modules and environments. The repository's default file
   is [`/config/_mvc.php`](#Emvicy-config-folder-example).
2. **Module configuration** <a id="Modules-config-folder"></a> — for each
   module, Emvicy loads PHP files in alphabetical filename order from
   `/modules/{moduleName}/etc/config/`, then the optional environment file
   `/modules/{moduleName}/etc/config/{moduleName}/config/{MVC_ENV}.php`.
   For example, module `Foo` with `MVC_ENV=develop` uses
   `modules/Foo/etc/config/Foo/config/develop.php`. The environment file is
   skipped when it does not exist. See the [common module config example](#Modules-config-folder-example)
   and [environment config example](#Modules-environment-config-file-example).
3. **Module order** — secondary modules are processed first, then the primary
   module. Secondary modules are discovered in alphabetical folder order. This
   lets primary-module settings replace settings assigned by secondary modules.
4. **Framework initialization** — after module configuration, Emvicy loads its
   initialization settings from `application/init/util/_mvc.php`.

When two loaded files assign the same key in `$aConfig`, the later assignment
normally determines its value. Framework initialization runs after the config
files and can also set or normalize core values, so check the initialization
code when changing a core `MVC_*` setting. Keep shared defaults in `/config/`
and put application-specific overrides in the primary module.

---

<a id="Modules-composer-json"></a>
## Module's composer.json

Extend a module with third-party libraries using Composer. The framework installer
can install the application and module Composer manifests using the bundled
`application/composer.phar`.

Write your requirements into the composer.json file which you find here:

_`composer.json`_  
~~~
/modules/{moduleName}/etc/config/{moduleName}/composer.json
~~~

On installation, Emvicy checks for Composer manifests and lock files and runs
Composer when the corresponding `vendor` directory is missing. You can also
install dependencies manually from the manifest directory.

_Installed vendor folder_  
~~~
/modules/{moduleName}/etc/config/{moduleName}/vendor
~~~

Module autoloaders are loaded from configured module Composer directories when
those modules are loaded.

**keep vendor libraries updated**

Use the Emvicy update command from the repository root:

~~~bash
ddev exec php emvicy update
~~~

---

<a id="Access-module-config-values"></a>
## Access module config values

Access module configuration array via the `\MVC\Config` Class.

_Example_
~~~php
$aModule = \MVC\Config::MODULE();
~~~

Alternativley you can access the module configuration array via `\MVC\Registry`.

_Alternative_
~~~
$aModule = \MVC\Registry::get('MODULE');
~~~

---

<a id="Access-MVC-config-values"></a>
## Access `MVC_*` config values

`\MVC\Config` exposes named static getters for the `MVC_*` settings it
supports and named setters for the settings that can be changed through this
API. A getter exists for many configuration values, but not every getter has a
matching setter. Configure values without a setter in the configuration files
before the application starts. `Config::init(array $aConfig): void` registers
the supplied configuration values during initialization; it is not a generic
runtime setter for individual keys. The lists below reflect the 109 getters
and 57 setters declared in the current `Config.php`.

```php
// Read a value.
$bLogSql = \MVC\Config::get_MVC_LOG_SQL();

// Change a value through the supported runtime setter.
\MVC\Config::set_MVC_LOG_SQL(false);
```

The named setters update the Registry and `$GLOBALS['aConfig']`. Their argument
and return types vary; use the signature shown below. `Config::MODULE()` returns
the primary module's configuration array by default. Pass a module name to read
another module's array:

```php
$aPrimaryModule = \MVC\Config::MODULE();
$aFooModule = \MVC\Config::MODULE('Foo');
```

For direct access to a registered value, `\MVC\Registry::get()` is also
available. It throws when the requested key is not registered. Prefer the
`Config` getter or setter when one exists.

### Public `get_MVC_*` methods

These are the public static getter declarations in
`application/library/MVC/Config.php`:

```php
get_MVC_LOG_CLOSURE()
get_MVC_LOG_AUTOLOADER(): bool
get_MVC_MODULE_PRIMARY_DIR(): string
get_MVC_MODULE_PRIMARY_CONTROLLER_DIR(): string
get_MVC_MODULE_PRIMARY_DATATYPE_DIR(): string
get_MVC_MODULE_PRIMARY_ETC_DIR(): string
get_MVC_ROUTING_FALLBACK(): string
get_MVC_METHODNAME_PRECONSTRUCT(): string
get_MVC_WEB_ROOT(): string
get_MVC_BASE_PATH(): string
get_MVC_APPLICATION_PATH(): string
get_MVC_PUBLIC_PATH(): string
get_MVC_LOG_FILE_DIR(): string
get_MVC_LOG_FILE_DEFAULT(): string
get_MVC_LOG_FILE_ERROR(): string
get_MVC_LOG_FILE_WARNING(): string
get_MVC_LOG_FILE_NOTICE(): string
get_MVC_LOG_FILE_POLICY(): string
get_MVC_LOG_FILE_EVENT(): string
get_MVC_LOG_FILE_EVENT_RUN(): string
get_MVC_LOG_DETAIL(): array
get_MVC_LOG_FORCE_LINEBREAK(): bool
get_MVC_LOG_PROCESS(): bool
get_MVC_LOG_QUEUE(): bool
get_MVC_LOG_CRON(): bool
get_MVC_APPLICATION_INIT_DIR(): string
get_MVC_VIEW_TEMPLATE_DIR(): string
get_MVC_LIBRARY(): string
get_MVC_MODULES_DIR(): string
get_MVC_CONFIG_DIR(): string
get_MVC_CACHE_DIR(): string
get_MVC_SSL_PORT(): int
get_MVC_SECURE_REQUEST(): bool
get_MVC_SESSION_NAMESPACE(): string
get_MVC_SESSION_PATH(): string
get_MVC_SESSION_OPTIONS(): array
get_MVC_SESSION_ENABLE(): bool
get_MVC_CLI(): bool
get_MVC_SMARTY_CACHE_STATUS(): bool
get_MVC_SMARTY_CACHE_DIR(): string
get_MVC_VIEW_TEMPLATE_DIR_CURRENT(): string
get_MVC_VIEW_TEMPLATE_DIR_ARRAY(): array
get_MVC_SMARTY_TEMPLATE_DEFAULT(): string
get_MVC_SMARTY_TEMPLATE_CACHE_DIR(): string
get_MVC_SMARTY_PLUGINS_DIR(): array
get_MVC_POLICY(): array
get_MVC_EVENT(): array
get_MVC_UNIQUE_ID(): string
get_MVC_SESSION(): Session|null
get_MVC_INFOTOOL_ENABLE(): bool
get_MVC_CORE(): array
get_MVC_ENV(): string
get_MVC_VERSION(): string
get_MVC_CACHE_CONFIG(): array
get_MVC_MODULE_PRIMARY_COMPOSER_DIR(): string
get_MVC_MODULE_PRIMARY_CONFIG_DIR(): string
get_MVC_MODULE_PRIMARY_MODEL_DIR(): string
get_MVC_MODULE_PRIMARY_POLICY_DIR(): string
get_MVC_MODULE_PRIMARY_VIEW_DIR(): string
get_MVC_MODULE_PRIMARY_STAGING_CONFIG_DIR(): string
get_MVC_MODULE_PRIMARY_NAME(): string
get_MVC_MODULE_PRIMARY_VIEW(): View|null
get_MVC_BIN_REMOVE(): string
get_MVC_BIN_FIND(): string
get_MVC_BIN_GREP(): string
get_MVC_BIN_MOVE(): string
get_MVC_BIN_XARGS(): string
get_MVC_BIN_SED(): string
get_MVC_BIN_PHP_BINARY(): string
get_MVC_BIN_PS(): string
get_MVC_LOG_EVENT_RUN(): bool
get_MVC_LOG_CACHE(): bool
get_MVC_EVENT_ENABLE_WILDCARD(): bool
get_MVC_LOG_REQUEST(): bool
get_MVC_LOG_REQUEST_IN(): bool
get_MVC_LOG_REQUEST_OUT(): bool
get_MVC_LOG_RESPONSE_IN(): bool
get_MVC_LOG_RESPONSE_OUT(): bool
get_MVC_LOG_FILE_REQUEST(): string
get_MVC_LOG_FILE_REQUEST_IN(): string
get_MVC_LOG_FILE_REQUEST_OUT(): string
get_MVC_LOG_FILE_RESPONSE_IN(): string
get_MVC_LOG_FILE_RESPONSE_OUT(): string
get_MVC_LOG_FILE_CACHE(): string
get_MVC_LOG_FILE_PROCESS(): string
get_MVC_LOG_FILE_QUEUE(): string
get_MVC_LOG_FILE_CRON(): string
get_MVC_LOG_SQL(): bool
get_MVC_LOG_FILE_SQL(): string
get_MVC_PHP_SERVER(): string
get_MVC_LOG_EVENT(): bool
get_MVC_LOG_DEFAULT(): bool
get_MVC_LOG_ERROR(): bool
get_MVC_LOG_WARNING(): bool
get_MVC_LOG_NOTICE(): bool
get_MVC_LOG_POLICY(): bool
get_MVC_ROUTING_DIR(): array
get_MVC_ROUTE_PREFIX(): string
get_MVC_QUEUE_ROUTE_PREFIX(): string
get_MVC_QUEUE_WORKER_AUTO_ROUTE_PREFIX(): string
get_MVC_QUEUE_RUN(): string
get_MVC_QUEUE_RUN_CLASSMETHOD(): string
get_MVC_QUEUE_WORKER_AUTO_ROUTE_RESOLVE_CLASSMETHOD(): string
get_MVC_QUEUE_RUNTIME_SECONDS(): int
get_MVC_PROCESS_MAX_PROCESSES_OVERALL(): int
get_MVC_PROCESS_PID_FILE_DIR(): string
get_MVC_CRON_ROUTE(): string
get_MVC_CRON_RUN_CLASSMETHOD(): string
get_MVC_ROUTE_CLASS(): string
```

### Public `set_MVC_*` methods

Only these MVC settings have named public static setters:

```php
set_MVC_LOG_CLOSURE(\Closure $cClosure): void
set_MVC_LOG_AUTOLOADER(bool $bVar = false): void
set_MVC_LOG_DETAIL(array $aLogDetail = array()): void
set_MVC_LOG_FORCE_LINEBREAK(bool $bForce = false): void
set_MVC_LOG_PROCESS(bool $bVar = false): void
set_MVC_LOG_QUEUE(bool $bVar = false): void
set_MVC_LOG_CRON(bool $bVar = false): void
set_MVC_CACHE_DIR(string $sCacheDir = ''): void
set_MVC_SESSION_NAMESPACE(string $sNamespace = ''): bool
set_MVC_SESSION_ENABLE(bool $bEnable = true): void
set_MVC_VIEW_TEMPLATE_DIR_CURRENT(string $sDir = ''): void
set_MVC_VIEW_TEMPLATE_DIR_ARRAY(array $aDir = array()): void
set_MVC_POLICY(array $aPolicy = array()): void
set_MVC_EVENT(array $aMvcEvent = array()): void
set_MVC_UNIQUE_ID(string $sMvcUniqueId = ''): void
set_MVC_SESSION(Session $oSession): void
set_MVC_INFOTOOL_ENABLE(bool $bVar = false): void
set_MVC_MODULE_PRIMARY_VIEW(View $oView): void
set_MVC_LOG_EVENT_RUN(bool $bVar = false): void
set_MVC_LOG_CACHE(bool $bVar = false): void
set_MVC_EVENT_ENABLE_WILDCARD(bool $bVar = false): void
set_MVC_LOG_REQUEST(bool $bVar = false): void
set_MVC_LOG_REQUEST_IN(bool $bVar = false): void
set_MVC_LOG_REQUEST_OUT(bool $bVar = false): void
set_MVC_LOG_RESPONSE_IN(bool $bVar = false): void
set_MVC_LOG_RESPONSE_OUT(bool $bVar = false): void
set_MVC_LOG_FILE_REQUEST(string $sLogFileName = ''): void
set_MVC_LOG_FILE_REQUEST_IN(string $sLogFileName = ''): void
set_MVC_LOG_FILE_REQUEST_OUT(string $sLogFileName = ''): void
set_MVC_LOG_FILE_RESPONSE_IN(string $sLogFileName = ''): void
set_MVC_LOG_FILE_RESPONSE_OUT(string $sLogFileName = ''): void
set_MVC_LOG_FILE_CACHE(string $sLogFileName = ''): void
set_MVC_LOG_FILE_PROCESS(string $sLogFileName = ''): void
set_MVC_LOG_FILE_QUEUE(string $sLogFileName = ''): void
set_MVC_LOG_FILE_CRON(string $sLogFileName = ''): void
set_MVC_LOG_SQL(bool $bVar = false): void
set_MVC_LOG_FILE_SQL(string $sLogFileName = ''): void
set_MVC_PHP_SERVER(string $sLogFileName = ''): void
set_MVC_LOG_EVENT(bool $bVar = false): void
set_MVC_LOG_DEFAULT(bool $bVar = false): void
set_MVC_LOG_ERROR(bool $bVar = false): void
set_MVC_LOG_WARNING(bool $bVar = false): void
set_MVC_LOG_NOTICE(bool $bVar = false): void
set_MVC_LOG_POLICY(bool $bVar = false): void
set_MVC_ROUTING_DIR(array $aDir = array()): void
set_MVC_ROUTE_PREFIX(string $sPrefix = ''): void
set_MVC_QUEUE_ROUTE_PREFIX(string $sPrefix = ''): void
set_MVC_QUEUE_WORKER_AUTO_ROUTE_PREFIX(string $sPrefix = ''): void
set_MVC_QUEUE_RUN(string $sPrefix = ''): void
set_MVC_QUEUE_RUN_CLASSMETHOD(string $sPrefix = ''): void
set_MVC_QUEUE_WORKER_AUTO_ROUTE_RESOLVE_CLASSMETHOD(string $sPrefix = ''): void
set_MVC_QUEUE_RUNTIME_SECONDS(int $iValue = 300): void
set_MVC_PROCESS_MAX_PROCESSES_OVERALL(int $iValue = 30): void
set_MVC_PROCESS_PID_FILE_DIR(string $sPrefix = ''): void
set_MVC_CRON_ROUTE(string $sPrefix = ''): void
set_MVC_CRON_RUN_CLASSMETHOD(string $sPrefix = ''): void
set_MVC_ROUTE_CLASS(string $sRouteClass = ''): void
```

<a id="appendix"></a>
## Appendix

The examples below show the purpose of each configuration location. They are
short extracts, not complete configuration files. Keep secrets in `/.env` and
use the checked-in files as the source for defaults.

<a id="Emvicy-config-folder-example"></a>
### Global defaults: `/config/_mvc.php`

This repository file initializes framework-wide defaults and derives paths from
the project root. Do not replace it with a small example file. Change shared
settings in an additional file under `/config/`, or override them in the
primary module configuration when the change belongs to the application.

Selected current defaults:

```php
// config/_mvc.php
$aConfig['MVC_PHP_SERVER'] = '127.0.0.1:1969';
$aConfig['MVC_CACHE_DIR'] = $aConfig['MVC_APPLICATION_PATH'] . '/cache';
$aConfig['MVC_ROUTE_PREFIX'] = '/~';
```

<a id="Modules-config-folder-example"></a>
### Shared module settings: `modules/Foo/etc/config/_mvc.php`

This file is loaded for module `Foo` in every environment. The repository's
Foo module uses it to add its Smarty plugin directory and routing fallback; it
also adds routing directories for installed modules:

```php
<?php

$aConfig['MVC_ROUTING_FALLBACK'] =
    '\\' . $aConfig['MVC_MODULE_PRIMARY_NAME'] . '\\Controller\\Index::notFound';

$aConfig['MVC_SMARTY_PLUGINS_DIR'][] =
    realpath(__DIR__ . '/../../') . '/etc/smartyPlugins';

$aConfig['MVC_ROUTING_DIR'][] =
    realpath(__DIR__ . '/../../../') . '/Phormix/etc/routing';
```

Only add routes for modules that are installed and whose routing directory
exists in your project.

<a id="Modules-environment-config-file-example"></a>
### Environment settings: `modules/Foo/etc/config/Foo/config/<MVC_ENV>.php`

The filename must match the value of `MVC_ENV` in `/.env`. This file is loaded
after Foo's shared `etc/config/*.php` files. For example, use it for settings
that should differ between development and production:

```php
<?php

declare(strict_types=1);

error_reporting(E_ALL);
date_default_timezone_set('Europe/Berlin');

// Development-only diagnostics.
$aConfig['MVC_LOG_AUTOLOADER'] = true;
$aConfig['MVC_INFOTOOL_ENABLE'] = true;

// Module-specific settings can be grouped under the module name.
$aConfig['MODULE']['Foo']['DB']['logging']['general_log'] = 'ON';
```

The last line assumes the module's `_db.php` has already initialized its DB
configuration. Keep passwords and other credentials in `/.env`, then read them
with `getenv()` from the relevant configuration file.

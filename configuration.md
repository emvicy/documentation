
# Configuration

- [Quick start](#quick-start)
- [Environment `/.env`](#Environment)
  - [MVC_ENV](#MVC_ENV)
  - [Custom .env variables](#custom-env-variables)
- [Config files, -places and reading order](#Config-files-places-and-reading-order)
  - [Emvicy config folder](#Emvicy-config-folder)
  - [Module's config folder](#Modules-config-folder)
  - [Module's environment config file](#Config-files-places-and-reading-order)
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
- see: [Module's environment config file](#Config-files-places-and-reading-order)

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
supports and named setters for the settings that can be changed. 
A getter exists for many configuration values, but not every getter has a
matching setter. Configure values without a setter in the configuration files
before the application starts. `Config::init(array $aConfig): void` registers
the supplied configuration values during initialization; it is not a generic
runtime setter for individual keys. 

_Example_  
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

_Example_
```php
$aPrimaryModule = \MVC\Config::MODULE();
$aFooModule = \MVC\Config::MODULE('Foo');
```

For direct access to a registered value, `\MVC\Registry::get()` is also
available. It throws when the requested key is not registered.  
Prefer the `Config` getter or setter when one exists.

---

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

_Extract from `config/_mvc.php`_  
```php
[..]
// config/_mvc.php
$aConfig['MVC_PHP_SERVER'] = '127.0.0.1:1969';
$aConfig['MVC_CACHE_DIR'] = $aConfig['MVC_APPLICATION_PATH'] . '/cache';
$aConfig['MVC_ROUTE_PREFIX'] = '/~';
[..]
```

<a id="Modules-config-folder-example"></a>
### Shared module settings: `modules/<Name>/etc/config/_mvc.php`

This file is loaded for module `<Name>` in every environment. The repository's
Foo module uses it to add its Smarty plugin directory and routing fallback; it
also adds routing directories for installed modules:

_Extract from `modules/<Name>/etc/config/_mvc.php`_
```php
<?php

[..]
$aConfig['MVC_ROUTING_FALLBACK'] = '\\' . $aConfig['MVC_MODULE_PRIMARY_NAME'] . '\\Controller\\Index::notFound';
$aConfig['MVC_SMARTY_PLUGINS_DIR'][] = realpath(__DIR__ . '/../../') . '/etc/smartyPlugins';
$aConfig['MVC_ROUTING_DIR'][] = realpath(__DIR__ . '/../../../') . '/Phormix/etc/routing';
[..]

```

Only add routes for modules that are installed and whose routing directory
exists in your project.

<a id="Modules-environment-config-file-example"></a>
### Environment settings: `modules/<Name>/etc/config/<Name>/config/<MVC_ENV>.php`

The filename must match the value of `MVC_ENV` in `/.env`. This file is loaded
after <Name>'s shared `etc/config/*.php` files. For example, use it for settings
that should differ between development and production:

_Extract from `modules/<Name>/etc/config/<Name>/config/<MVC_ENV>.php`_
```php
<?php

declare(strict_types=1);

error_reporting(E_ALL);
date_default_timezone_set('Europe/Berlin');

[..]

// Development-only diagnostics.
$aConfig['MVC_LOG_AUTOLOADER'] = true;
$aConfig['MVC_INFOTOOL_ENABLE'] = true;

// Module-specific settings can be grouped under the module name.
$aConfig['MODULE']['Foo']['DB']['logging']['general_log'] = 'ON';

[..]

```

The last line assumes the module's `_db.php` has already initialized its DB
configuration. Keep passwords and other credentials in `/.env`, then read them
with `getenv()` from the relevant configuration file.

# Emvicy 3.x architecture

Emvicy is a PHP framework organized around MVC and modules. This page describes
the paths and startup flow present in this repository.

## MVC layers

- `application/library/MVC` contains the framework core: application startup,
  routing, controllers, events, policies, HTTP helpers, cache, database models,
  DataTypes and supporting utilities.
- `application/library/App` contains application-level classes, including the
  default application tables and controllers.
- `modules/<Name>` contains independently named application or reusable module
  code. Modules can contain their own controllers, models, DataTypes, policies,
  views, templates, tests and `etc` configuration.
- `public` is the web document root and contains `index.php` and public assets.

## Request startup

`public/index.php` loads `application/init/util/bootstrap.php`, then constructs
`MVC\Application`. The bootstrap loads environment and configuration, checks
installation state, adds configured include paths and loads
`application/vendor/autoload.php`. It registers the framework's class-to-file
autoloading. `MVC\Application` initializes the core services, including events,
error handling, cache, routing and policies, then dispatches the resolved
controller.

The CLI entry point is the root `emvicy` script. It loads
`application/init/util/loader.php` and the Emvicy CLI implementation.

## Modules and namespaces

Module source lives under `modules/<Name>`. Existing source uses the module
name as its top-level namespace, for example `Foo\Controller` and
`Foo\Model\Worker`. The framework namespace is `MVC`, with sub-namespaces such
as `MVC\DataType` and `MVC\MVCTrait`. Application classes commonly use `App`.

The module skeleton is `application/init/skeleton/Module`. It provides the
starting layout and configuration for a module. Existing modules vary; use the
skeleton and nearby implementations as guidance rather than assuming every
module has every directory.

## Configuration and dependencies

Global configuration is under `config`. Module configuration is under
`modules/<Name>/etc/config`, with environment-specific files under
`etc/config/<Name>/config`. The `.env` file supplies environment values such as
`MVC_ENV` and secrets. See [configuration](configuration.md).

Composer manifests are split between the repository root and `application`.
The root manifest sets Composer's vendor directory to `application/vendor`;
the application manifest declares runtime libraries and development tools. The
bootstrap loads that application autoloader and can load a separately
configured Composer autoloader. See [installation](installation.md).

## Tests and analysis

### Emvicy Tests

Core PHPUnit tests are under `application/library/Test`, split into `Unit` and
`Feature`, and use `application/library/Test/phpunit.xml`. Module tests live
under each module's `Test` directory. PHPStan uses the root `phpstan.neon`;
see [testing](testing.md).

You can call Emvicy's tests with `php emvicy check:test:emvicy`.

### Module Tests

Module tests live under each module's `Test` directory. PHPUnit tests are
split into `Unit` and `Feature`, and use module's `modules/<Name>/Test/phpunit.xml`.

You can call a module's tests with `php emvicy check:test:module <Name>`. 


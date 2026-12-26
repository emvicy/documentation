# Installation

Emvicy 3.x requires PHP 8.4 or newer and runs on Linux. The repository includes
a DDEV configuration for local development; it uses PHP 8.6 at the time this
documentation was updated. The Composer requirement (`>=8.4`) is the supported
minimum.

## Create an Emvicy 3.x project

The root README provides the Composer project command:

```bash
composer create-project emvicy/emvicy:3.x-dev Emvicy_3.x-dev
cd Emvicy_3.x-dev
```

The root `composer.json` directs the application dependencies to
`application/vendor`. For a checkout or an environment where the project
creation hook did not install dependencies, install them from the application
Composer manifest:

```bash
composer install --working-dir=application
```

Do not run Composer install in the repository root with a configuration that
would create a root-level `vendor` directory. See [directory structure](directory-structure.md)
and [configuration](configuration.md) for the two Composer manifests and
application configuration paths.

## DDEV

The checked-in `.ddev/config.yaml` sets `public` as the document root, PHP 8.6,
Apache-FPM and MariaDB 10.11. Start the project with DDEV and use the project
hostname shown by `ddev describe`:

```bash
ddev start
ddev describe
```

Run project CLI commands inside the web container, for example:

```bash
ddev exec php emvicy
```

The project README's `php emvicy serve` example applies to a direct local PHP
development server. With DDEV, open the DDEV URL instead of starting a second
server with that command.

## Direct local PHP server

After installing dependencies and creating a primary module, start the
development server from the repository root:

```bash
php emvicy serve
```

The CLI command serves `public/`; the default address is
`http://127.0.0.1:1969`. See [creating a module](creating-a-module.md) before
opening the application if no primary module is configured yet.

## Requirements

The `application/composer.json` declares PHP `>=8.4` and required extensions,
including ctype, curl, dom, fileinfo, filter, iconv, intl, json, libxml,
mbstring, PDO, pcntl, Phar, posix, Reflection, session, SimpleXML, SPL and zip.
The exact PHP extensions should be checked against that Composer manifest for
the PHP environment being used.

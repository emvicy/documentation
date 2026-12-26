# Testing and static analysis

## Core PHPUnit suites

Core tests are in `application/library/Test/Feature` and
`application/library/Test/Unit`. Their configuration is
`application/library/Test/phpunit.xml`, which loads
`application/init/util/loader.php` and defines the Feature and Unit suites.

Run the suites:

```bash
php emvicy check:test:emvicy
```
- runs Emvicy PHPUnit self-tests && performs an update dry-run on all `composer.json` files (modules included). Add parameter json to Return: JSON {"bSuccess":bool,"aMessage":[]}}.


## Module tests

The module skeleton provides a `Test/phpunit.xml` with Unit and Feature suites.
Run a module's test configuration from the repository root, for example:

```bash
php emvicy check:test:module <Name>
```
- runs modules PHPUnit test in module `Foo`. Add parameter json to Return: JSON {"bSuccess":bool,"aMessage":[]}}.

Check the selected module's configuration and bootstrap before relying on this
example; module layouts can differ.

## Module PHPStan

```bash
php emvicy check:phpstan:module <Name> <iLevel>
```

The module skeleton provides a separate PHPStan configuration under `modules/<Name>/etc/config/<Name>/config/phpstan.neon` with a default level `0`.

~~~bash
parameters:
    level: 0
    paths:
        - ../../../../Controller
        - ../../../../DataType
        - ../../../../Model
        - ../../../../Policy
        - ../../../../Test
        - ../../../../View
    excludePaths:
        analyse:
            - ../vendor
    tmpDir: /tmp/phpstan
~~~

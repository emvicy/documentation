# PHPStan

PHPStan finds bugs in your code without writing tests. It's open-source and free.

```bash
php emvicy test:phpstan [?module] [?json]
```

**Usage**

- run Module `Foo` phpstan: `php emvicy test:phpstan Foo`
- run Emvicy Core phpstan: `php emvicy test:phpstan`

Add parameter `json` to Return JSON  Output.

**Module tests**

The module skeleton provides a separate PHPStan configuration under `modules/<Name>/etc/config/<Name>/config/phpstan.neon` with a default level `0`.

~~~
parameters:
    level: 0
    scanDirectories:
        - ../../../../../../application/library
        - ../../../../../
    scanFiles:
        - ../../../../../../application/init/util/functions.php
    paths:
        - ../../../../Controller
        - ../../../../DataType
        - ../../../../etc
        - ../../../../Model
        - ../../../../Policy
        - ../../../../Test
        - ../../../../View
    excludePaths:
        analyse:
            - ../vendor
    tmpDir: /tmp/phpstan
~~~

**Emvicy Core tests**

PHPStan for Emvicy Core uses the PHPStan configuration under `application/phpstan.neon`.  

---

For more Information about phpstan see <a href="https://phpstan.org/" target="_blank" rel="nofollow">phpstan.org</a>


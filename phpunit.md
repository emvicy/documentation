# PHPUnit

The testing framework for PHP.

```bash
php emvicy test:phpunit [?module] [?json]
```

**Usage**

- run Module `Foo` phpunit: `php emvicy test:phpunit Foo`
- run Emvicy Core phpunit: `php emvicy test:phpunit`

Add parameter `json` to Return JSON  Output.

**Module tests**

The module skeleton provides a separate PHPUnit configuration under `modules/<Name>/Test/phpunit.xml`.

~~~
<?xml version="1.0" encoding="UTF-8"?>
<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="../../../application/vendor/phpunit/phpunit/phpunit.xsd"
         bootstrap="../../../application/init/util/loader.php"
         colors="true"
         recordTestRunHistory="false"
>
    <testsuites>
        <testsuite name="Feature">
            <directory>Feature</directory>
        </testsuite>
        <testsuite name="Unit">
            <directory>Unit</directory>
        </testsuite>
    </testsuites>

    <source>
        <include>
            <directory>../../../application/library/App/</directory>
            <directory>../../../application/library/Emvicy/</directory>
            <directory>../../../application/library/MVC/</directory>
            <directory>../Controller/</directory>
            <directory>../Model/</directory>
            <directory>../DataType/</directory>
            <directory>../Policy/</directory>
            <directory>../View/</directory>
        </include>
    </source>

    <php>
        <env name="MVC_ENV" value="test"/>
        <env name="BCRYPT_ROUNDS" value="4"/>
        <env name="CACHE_DRIVER" value="array"/>
        <!-- <env name="DB_CONNECTION" value="sqlite"/> -->
        <!-- <env name="DB_DATABASE" value=":memory:"/> -->
        <env name="MAIL_MAILER" value="array"/>
        <env name="QUEUE_CONNECTION" value="sync"/>
        <env name="SESSION_DRIVER" value="array"/>
        <env name="TELESCOPE_ENABLED" value="false"/>
    </php>
</phpunit>
~~~

**Emvicy Core tests**

Emvicy Core tests are located in 
- `application/library/Test/Feature` 
- `application/library/Test/Unit`

Their configuration is `application/library/Test/phpunit.xml`,
which loads `application/init/util/loader.php` and defines the Feature and Unit suites.

---

For more Information about PHPUnit see <a href="https://phpunit.de/" target="_blank" rel="nofollow">phpunit.de</a>

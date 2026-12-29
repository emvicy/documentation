# PHP lint

PHP provides a built-in linter via the CLI option `php -l`, which checks PHP files for syntax errors without executing the code.

Emvicy wraps this functionality in a command.

```bash
php emvicy test:lint [?module] [?vendor] [?json] 
```

**Usage**

- Lint Module `Foo`: `php emvicy test:lint Foo`
- Lints whole application: `php emvicy test:lint`

Add parameter `json` to Return JSON  Output.  
Add parameter `vendor` to lint `vendor` directories also.

---

**Example**

_lint module `Foo` and receive JSON Output_  
~~~bash
php emvicy test:lint Foo json
~~~
~~~
{
  "bSuccess": false,
  "aMessage": {
    "Deprecated": [
      "smarty_insert_parentChild(): Optional parameter $aParameter declared before required parameter $oSmarty is implicitly treated as a required parameter …"
    ]
  }
}
~~~
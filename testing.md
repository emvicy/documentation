# Testing and static analysis

To protect your application from vulnerabilities, Emvicy provides a comprehensive testing framework that includes PHPUnit and PHPStan. PHPUnit is used for unit and feature testing, while PHPStan is used for static analysis. By running these tests regularly, you can ensure that your application is secure and free from bugs.

So a good approach is to run these tests regularly as part of your development workflow.

**PHP lint**  
- Emvicy provides easy linting of separate Modules or even the whole application.
- For more Information see [PHP lint](/3.x/phplint).

**PHPStan**    
- PHPStan for Emvicy Core uses the root `application/phpstan.neon`  
- PHPStan for Module uses `modules/<Name>/etc/config/<Name>/config/phpstan.neon`;
- For more Information see [PHPStan](/3.x/phpstan).

**PHPUnit**
- Core PHPUnit tests are under `application/library/Test`, split into `Unit` and `Feature`, and use `application/library/Test/phpunit.xml`.
- Module tests live under each module's `Test` directory.
- PHPUnit tests are split into `Unit` and `Feature`, and use module's `modules/<Name>/Test/phpunit.xml`.
- For more Information see [PHPUnit](/3.x/phpunit).


# Composer Audit Security Checker

The [Composer Audit Security Checker](https://github.com/phpro/grumphp/blob/v2.x/doc/tasks/securitychecker/composeraudit.md)
is a task that checks if your application uses dependencies with known security vulnerabilities.
It uses the [Composer Audit](https://getcomposer.org/doc/03-cli.md#audit) command line.

Individual advisories can be ignored via the `composer.json` file as described in the
[Composer Documentation](https://getcomposer.org/doc/06-config.md#advisories).

The following options are available in the `grumphp.yml` configuration file:

```yaml
parameters:
    # Action to take when packages are abandoned and therefore no longer receive security 
    # updates. Possible values are: ignore, report, fail. Default is "fail".
    securitychecker.abandoned: fail
    
    # Whether composer dev requirements should be ignored. When set to true, the testing suite 
    # will only block on production vulnerabilities, but will still report on vulnerabilities
    # found in dev dependencies. Default is true.
    securitychecker.no_dev: true
    
    # When this option is set to false, the task will only run when the composer.lock file has
    # changed. If it is set to true, the composer.lock file will be checked on every commit. 
    # Default is true.
    securitychecker.run_always: true
    
    # Whether security vulnerabilities should be treated as blocking or not. 
    # This value should be true for all applications/projects and is only allowed to be
    # overridden in libraries/bundles. Set to false if you want to allow commits even when
    # vulnerabilities are found. This is useful for libraries and bundles, where the
    # composer.lock file is excluded from git and thus the developer has less control over
    # which exact version is installed during automated tests. The system will still warn
    # about vulnerabilities found. Default is true.
    securitychecker.blocking: true 
```

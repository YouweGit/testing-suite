# Upgrading
## Upgrading from version 3.x to version 4

### Requirements
- Composer version >=2.8 is required. If you have Composer installed as (dev) dependency in your project, then update if necessary. Otherwise make sure your composer binary has a compatible version.

### Configure PHPMD 3.x
It is strongly advised to upgrade your PHPMD to version 3.x. After upgrading, convert your `pdepend.xml` configuration 
file to a `pdepend.yml` using `vendor/bin/pdepend --migrate-configuration` (note: a manual migration is needed when
your project is on Symfony 8 or higher).

### Configure Composer Validate Autoload task
The task [Composer Validate Autoload](docs/components/composer-validate-autoload.md) is now enabled. Upon a first run it
might be that the task fails because of class names in your project that do not match the file names. Common errors
consist of
- a mismatch in capitalization (to be fixed by renaming either the class or the file)
- a typo in either the class name or the file name (to be fixed by renaming either the class or the file)
- a fixture file that should have been excluded from the classmap but currently isn't (see
  [Composer Documentation](https://getcomposer.org/doc/04-schema.md#exclude-files-from-classmaps) for how to exclude
  files from the classmap)

### Migrate Security Checker allow list
Old allow list configuration in `grumphp.yml`
```
parameters:
  securitychecker.allow_list:
    - CVE-2002-0121 # Will be resolved in PIMBBBPROJ-123 (upgrade to 10)
    - CVE-2002-0128 # Will be resolved in PIMBBBPROJ-123 (upgrade to 10)
```

New allow list configuration in `composer.json`
- parameter `securitychecker.allow_list` is removed
- `ignore-id` can either be a `simple list` or `with reasons`
#### For composer versions between 2.8 and 2.10:
- configuration is done with `config.audit.ignore` in `composer.json`

```
# simple list
"config": {
    "audit": {
        "ignore": ["CVE-1234"]
    }
}
```
```
# with reason
"config": {
    "audit": {
        "ignore": {
            "CVE-1234": "Will be resolved in PIMBBBPROJ-123 (upgrade to 10)"
        }
    }
}
```

To ignore abandoned packages, set the `config.audit.abandoned` value in `composer.json`
```
"config": {
    "audit": {
        "abandoned": "ignore"
    }
}
```
#### For composer versions >= 2.10:
- configuration is done with `config.policy.advisories.ignore-id` in composer.json`
```
# simple list
"config": {
    "policy": {
        "advisories": {
            "ignore-id": ["CVE-1234", "GHSA-xx"]
        }
    }
}
```
```
# with reason
"config": {
    "policy": {
        "advisories": {
            "ignore-id": {
                "CVE-1234": "Will be resolved in PIMBBBPROJ-123 (upgrade to 10)",
                "GHSA-xx": "Will be resolved in PIMBBBPROJ-123 (upgrade to 10)"
            }
        }
    }
}
```

To ignore abandoned packages, set the `config.policy.abandoned.ignore` value in `composer.json`
```
"config": {
    "policy": {
        "abandoned": {
            "ignore": {
                "vendor/*": "Scheduled for replacement next quarter.",
                "vendor/legacy": {
                    "on-block": false,
                    "reason": "Allow in updates but still report."
                }
            }
        }
    }
}
```
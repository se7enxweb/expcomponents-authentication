# expcomponents-authentication

The purpose of the Authentication component is to provide support for different means of identification and authentication of users using different providers and protocols.

This is the Exponential Components fork of [zetacomponents/Authentication](https://github.com/zetacomponents/Authentication),
maintained by 7x (se7en.x) and the Exponential Foundation for Exponential and anyone else
who uses the Zeta Components Authentication component on current PHP versions. All credit for the
component goes to the Zeta Components authors listed in `composer.json` and `CREDITS`;
the upstream copyright notices (`NOTICE`) and the Apache License 2.0 (`LICENSE.txt`)
are kept unchanged.

## What is different from upstream

- The package is `se7enxweb/expcomponents-authentication` and replaces `zetacomponents/authentication`,
  so a project that requires the upstream package gets this one in its place.
- It requires the Exponential forks of the components it builds on (`se7enxweb/expcomponents-base`),
  which replace their upstream packages in the same way.
- The class names (`ezc*`) and the API are unchanged.
- Changes made in this fork are listed in `ChangeLog`.

## Installation

```bash
composer require se7enxweb/expcomponents-authentication
```

## Tests

```bash
composer update
vendor/bin/phpunit
```

The suite runs on every push for PHP 7.4, 8.0, 8.1, 8.2, 8.3, 8.4, 8.5 and 8.6.

## PHP 8.6 compatibility

The component runs on PHP 8.6. What was checked:

- The test suite (252 tests) on PHP 8.6 and 8.5 with `error_reporting=-1`
  and PHPUnit's `convertDeprecationsToExceptions`, so that any deprecation
  raised by the component fails the run.
- `php -l` of every file in `src/` and `tests/` on PHP 7.4 (the oldest
  version the suite runs on), 8.0 and 8.6.
- The workflow in `.github/workflows` runs the suite on PHP 7.4 to 8.6.

The repository configures no static analysis (PHPStan, PHPCompatibility).

What changed for 8.6:

Nothing in the component needed to change. No deprecated construct
(non-canonical casts, the backtick operator, `__sleep()`/`__wakeup()`,
implicitly nullable parameters, driver-specific constants, dynamic
properties) is used in `src/`; the LDAP filter uses `ldap_escape()` and the
one-argument URI form of `ldap_connect()`, both current.

PHP 8.5 and 8.6 changes relevant to this component:

- Extension functions the filters call: ldap (LDAP filter), openssl,
  bcmath or gmp (OpenID and TypeKey filters), session (session handling).
- Deprecations introduced in 8.5 and 8.6 do not occur in the component.

Where problems could still come up:

- The LDAP filter is not exercised: its 31 tests need an LDAP server
  and are skipped. Behaviour of the ldap extension on 8.6 is untested here.
- The OpenID tests are marked incomplete upstream (75 skipped through the
  test's own setup); the OpenID filter is linted but hardly executed.
- Four tests that expect unreadable or unwritable files fail when the
  suite runs as root (root can read and write them anyway); they fail the
  same way on PHP 8.5 and are not an 8.6 issue.
- Code paths without tests and the dependency
  `se7enxweb/expcomponents-base`.

To find them in your own installation, run with all errors shown, including
deprecations (`error_reporting=E_ALL`, `display_errors=1` or a log you
read), and run the component's tests on your PHP version:

```bash
composer update
php -d error_reporting=-1 -d display_errors=1 vendor/bin/phpunit
```

Report problems as an issue on
[se7enxweb/expcomponents-authentication](https://github.com/se7enxweb/expcomponents-authentication/issues), with the
PHP version, the message and the code that triggers it.

## License

Apache License 2.0, see `LICENSE.txt` and `NOTICE`.

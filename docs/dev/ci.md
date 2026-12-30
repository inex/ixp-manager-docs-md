# Continuous Integration

IXP Manager grew out of a code base and schema that started in the early '90s. Long before [test driven development](http://phpunit.de/) or [behaviour driven development](http://behat.org/) was fashionable for PHP. However, as IXP Manager is taking over more and more critical configuration tasks, we continue to back fill automated testing with continuous integration.

We use [GitHub Actions](https://github.com/features/actions) for continuous integration which is provided free for public repositories.

Our current build status is: [![Build Status](https://github.com/inex/IXP-Manager/actions/workflows/ci-ex-dusk.yml/badge.svg)](https://github.com/inex/IXP-Manager/actions)

The CI system runs the full suite of tests every time a commit is pushed to GitHub. As such, any *build failing* states are usually transitory. **Official IXP Manager releases are only made when all tests pass.**

We use two types of unit tests:

1. [PHP Unit](http://phpunit.de/) for standard unit tests;
2. [Laravel Dusk](https://laravel.com/docs/12.x/dusk) for browser based tests.

We also use [Psalm](https://psalm.dev/) for static code analysis.

The following are basic instructions on how to set up tests and an overview (or links) to some of the tests we have implemented.

**DISCLAIMER:** This is not a tutorial on unit testing, phpunit, Laravel Dusk, Psalm or anything else. If you have no experience with these tools, please read up on them elsewhere first.


## Setting Up PHPUnit Tests

Documentation by real example can be found via the [GitHub Actions workflow files](https://github.com/inex/IXP-Manager/tree/main/.github/workflows) and [the CI data directory](https://github.com/inex/IXP-Manager/tree/main/data/ci) which contains scripts, database dumps and configurations.

Testing assumes [*known good sample data*](https://github.com/inex/IXP-Manager/blob/main/data/ci/ci_test_db_data.sql) which contains a small mix of customers with different configuration options. The files generated from this database are tested against [known good](https://github.com/inex/IXP-Manager/tree/main/data/ci/known-good) configuration files.

The PHPUnit tests always run in the CI test environment defined by [`.env.ci`](https://github.com/inex/IXP-Manager/blob/main/.env.ci), and never use or change your own `.env`:

* [`phpunit.xml`](https://github.com/inex/IXP-Manager/blob/main/phpunit.xml) sets `APP_ENV=testing`, so Laravel loads `.env.testing` instead of `.env`.
* `tests/bootstrap.php` recreates `.env.testing` from `.env.ci` at the start of every run. It is gitignored; don't edit it. See *Why `.env.testing` is gitignored* below.
* `phpunit.xml` also forces the database to `ixp_ci`. **The tests wipe and reseed this database**, so use it only for testing.

The tests automatically migrate the database schema and seed it with the known good sample data. `.env.ci` connects to MySQL on `127.0.0.1` as user `ixp_ci` with password `ixp_ci`, and these are the credentials CI uses. Don't run the tests as `root`. As an administrative MySQL user, create the database and a user that can only access it:

```mysql
CREATE DATABASE ixp_ci CHARACTER SET = 'utf8mb4' COLLATE = 'utf8mb4_unicode_ci';
CREATE USER 'ixp_ci'@'localhost' IDENTIFIED BY 'ixp_ci';
GRANT ALL PRIVILEGES ON `ixp_ci`.* TO 'ixp_ci'@'localhost';
```

One migration creates a trigger. If binary logging is enabled on your MySQL server (the default in MySQL 8, but not in Laravel Herd), a user without global privileges can only create triggers once `log_bin_trust_function_creators` is enabled:

```mysql
SET PERSIST log_bin_trust_function_creators = 1;
```

If you need different credentials locally, set them as shell environment variables when running the tests, which take precedence over `.env.ci`. For example:

```sh
DB_USERNAME=myuser DB_PASSWORD=mypassword ./vendor/bin/phpunit
```

### Why `.env.testing` is gitignored

`.env.testing` is a generated working copy, not a configuration file, so it is correctly gitignored. Don't commit it, and don't try to rename `.env.ci` to `.env.testing`. The test environment is defined in `.env.ci`, which is committed. Make any changes to the test environment there.

Some tests need different settings, such as a feature that is disabled by default. These tests use `Tests\Trait\ModifiesEnv` to edit the active env file while they run, then restore it afterwards. If a run is interrupted part-way through a test (by Ctrl-C or a fatal error), the edit is not restored. Because `.env.testing` is a throwaway copy:

* an interrupted run never leaves a committed file modified, where the change could be committed by accident;
* the next run starts from a fresh copy of `.env.ci`, so stale settings can't make later tests pass or fail for the wrong reasons.

## Setting Up Laravel Dusk

Please review the [official documentation here](https://laravel.com/docs/12.x/dusk).

You need to ensure the development packages for IXP Manager are installed via:

```sh
# move to the root directory of IXP Manager
cd $IXPROOT
composer install --dev

# install the ChromeDriver version that matches your installed Chrome / Chromium,
# and again whenever the browser is updated:
php artisan dusk:chrome-driver --detect
```

Then run any browser test like any other test:

```sh
./vendor/bin/phpunit tests/Browser/VlanControllerTest.php
```

To watch a test in the browser, set `DUSK_SLOW` to the number of milliseconds to wait before each action, such as a click or a page load. Without it, the browser is hidden and the tests run at full speed:

```sh
DUSK_SLOW=500 ./vendor/bin/phpunit tests/Browser/VlanControllerTest.php
```

There is nothing else to start and no configuration to change. Like all the other tests, the Dusk tests use `.env.testing` and the `ixp_ci` database, and never use or change your own `.env`. They start ChromeDriver and their own web server, and stop them when they finish.

* The web server uses `http://127.0.0.1:8000`, which is `APP_URL` in `.env.ci`. If something else is using that port, such as your own `php artisan serve`, the tests stop with an error rather than risk testing your development environment. Stop the other server first. If a test run was killed, its web server may still be running: `lsof -i :8000` shows it.
* The web server only reads `.env.testing`, so database credentials set as shell environment variables (see above) do not apply to the Dusk tests.
* Every form and AJAX request needs a valid CSRF token. Laravel can also accept a request because the browser says that it comes from the same site, but browsers only say so for HTTPS sites and `localhost`. The web server ignores this (see `tests/server.php`), so that the tests notice a form that has lost its token.
* Don't run the Dusk tests at the same time as other tests. They share the database and `.env.testing`.
* `php artisan dusk` reads your own `.env` first and passes its settings on to the tests, which then refuse to run. Use `./vendor/bin/phpunit`, or `php artisan dusk --env=testing`.

## Test Database - Users, Passwords and API Keys

| Username | Privilege | Password | API Key |
|:--|:--|:--|:--|
| `travis` | *SUPERADMIN* | `travisci` | `ixpm_iqLw1OF50aPU_XX3U8cGvlRiaf7YLX8a41uSJVqBbRAAl0LfKVo` |
| `imcustadmin` | *CUSTADMIN* | `travisci` |  `ixpm_GcMPPjWig7w2_G6yoQYvkQSLhfkOuhwEYoULcsM512Vjt2sQ532` |
| `hecustadmin` | *CUSTADMIN* | `travisci` | |
| `imcustuser` | *CUSTUSER* | `travisci` | `ixpm_v7zO4TmaX3Ft_bo4NB55lMRFPSqoNDCv34xDkwg8d2WK01bMzif` |
| `hecustuser` | *CUSTUSER* | `travisci` | |


## Writing Tests

New and changed tests must fit into the existing test suite. We will ask for changes to pull requests whose tests don't follow these conventions, including tests written with AI tools.

* **Extend the existing tests.** The `tests/` directory mirrors `app/`. For example, `app/Http/Controllers/FooController.php` is tested in `tests/Http/Controllers/FooControllerTest.php`. Add test methods to the existing test class for the code you changed, and update existing tests when behaviour changes, rather than writing separate, standalone tests. Only create a new test class when none exists, in the matching directory.
* **Make sure your test runs.** [`phpunit.xml`](https://github.com/inex/IXP-Manager/blob/main/phpunit.xml) only runs the test directories it lists. Don't use `php artisan make:test`, which creates tests in `tests/Feature` or `tests/Unit`: neither is listed, so those tests never run. Check that a new test appears in `./vendor/bin/phpunit --list-tests`.
* **Follow the conventions.** Extend `Tests\TestCase` and name test methods `public function testWhatItChecks(): void`. We don't use Pest, `#[Test]` attributes or model factories.
* **Use the test data.** Use the seeded test database, the users and API keys in the table above (through helpers such as `$this->getSuperUser()`), and the traits in `tests/Trait`. Create extra records in the test itself only when you need them.
* **Test at the right level.** Test controllers and APIs with HTTP tests for each relevant privilege level. Compare generated configuration and exports with the files in `data/ci/known-good/`. Test UI create, edit and delete flows with the Dusk tests in `tests/Browser`.

## Running Unit Tests

To run the tests, run PHPUnit from the root directory of IXP Manager. This runs everything except the Dusk / browser tests, which are slower and need ChromeDriver (see *Setting Up Laravel Dusk* above):

```sh
❯ cd $IXPROOT
❯ ./vendor/bin/phpunit
PHPUnit 12.5.50 by Sebastian Bergmann and contributors.

Runtime:       PHP 8.4.29
Configuration: /Users/barryo/dev/ixpm-inex/phpunit.xml

.............................................................   61 / 1054 (  5%)
.............................................................  122 / 1054 ( 11%)
.............................................................  183 / 1054 ( 17%)
.............................................................  244 / 1054 ( 23%)
.............................................................  305 / 1054 ( 28%)
.............................................................  366 / 1054 ( 34%)
.............................................................  427 / 1054 ( 40%)
.............................................................  488 / 1054 ( 46%)
.............................................................  549 / 1054 ( 52%)
.............................................................  610 / 1054 ( 57%)
.............................................................  671 / 1054 ( 63%)
.............................................................  732 / 1054 ( 69%)
.............................................................  793 / 1054 ( 75%)
.............................................................  854 / 1054 ( 81%)
.............................................................  915 / 1054 ( 86%)
.............................................................  976 / 1054 ( 92%)
............................................................. 1037 / 1054 ( 98%)
.................                                             1054 / 1054 (100%)

Time: 01:25.406, Memory: 159.00 MB

OK (1054 tests, 4979 assertions)
```

To run the Dusk / browser tests:

```sh
❯ ./vendor/bin/phpunit --testsuite 'Dusk / Browser Test Suite'
PHPUnit 12.5.50 by Sebastian Bergmann and contributors.

Runtime:       PHP 8.4.29
Configuration: /Users/barryo/dev/ixpm-inex/phpunit.xml

................................................................. 65 / 65 (100%)


Time: 04:57.597, Memory: 81.00 MB

OK (65 tests, 2812 assertions)
```

You can also limit tests to specific test suites:

```
$ ./vendor/bin/phpunit --testsuite 'Docstore Test Suite'
$ ./vendor/bin/phpunit --testsuite 'IXP Manager Test Suite'
```

Or specific test directories:

```
$ ./vendor/bin/phpunit tests/API
$ ./vendor/bin/phpunit tests/Utils
```

Or a specific class (for a Dusk test, give its path, as `--filter` alone does not look in `tests/Browser`):

```
$ ./vendor/bin/phpunit --filter 'MrtgTest'
$ ./vendor/bin/phpunit tests/Browser/ApiKeyControllerTest.php
```

Or a specific test method:

```
$ ./vendor/bin/phpunit --filter 'MrtgTest::testMrtgConfigurationGeneration'
```


## Running Psalm Static Code Analysis

This is very easy if you've following the above `composer install --dev` step:

```sh
$ ./vendor/bin/psalm
Target PHP version: 8.4 (inferred from current PHP version).

Scanning files...

Analyzing files...

░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  60 / 531 (11%)
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ 120 / 531 (22%)
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ 180 / 531 (33%)
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ 240 / 531 (45%)
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ 300 / 531 (56%)
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ 360 / 531 (67%)
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ 420 / 531 (79%)
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ 480 / 531 (90%)
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░

------------------------------

       No errors found!

------------------------------
```

## Updating sample data

As the IXP Manager database schema changes over time, it will periodically be necessary to update the CI database sample data to keep it's structure in sync.

The general workflow for this is as follows. It uses the `ixp_ci` database and credentials from `.env.ci`. The `--env=ci` option makes artisan read `.env.ci` instead of your own `.env`:

 - Drop and recreate the database:
```sql
    DROP DATABASE ixp_ci;
    CREATE DATABASE ixp_ci CHARACTER SET = 'utf8mb4' COLLATE = 'utf8mb4_unicode_ci';
```
 - Run the old migrations
```shell
php ./artisan migrate --env=ci
```
 - Import old sample data:
```shell
cat data/ci/ci_test_db_data.sql  | mysql -h 127.0.0.1 -u ixp_ci -pixp_ci ixp_ci
```
 - Ensure the migrations to be included are put in place. This may involve writing them, moving the file, or changing git commit.
 - Apply the new migrations:
```shell
php ./artisan migrate --env=ci
```
 - Take the updated CI data dump:
```shell
mysqldump --ignore-table=ixp_ci.migrations --no-create-info --complete-insert --no-create-db --skip-triggers --no-tablespaces -h 127.0.0.1 -u ixp_ci -pixp_ci ixp_ci > data/ci/ci_test_db_data.sql
```
 - And finally, commit the changes to the repository.
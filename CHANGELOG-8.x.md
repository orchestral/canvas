# Changes for 8.x

This changelog references the relevant changes (bug and security fixes) done to `orchestra/canvas`.

## 8.12.0

Released: 2024-12-01

### Changes

* Support `Orchestra\Testbench\Console\Commander` changes.

## 8.11.9

Released: 2024-06-18

### Changes

* Improves `make:user-model` command when `laravel/sanctum` is not installed.

## 8.11.8

Released: 2024-03-21

### Fixes

* Fixes hidden `make:migration` command from Canvas CLI.
* Support `AsCommand` aliases usage.

## 8.11.7

Released: 2024-02-07

### Fixes

*  Fixes running `make:view` the view is scaffolded inside the vendor folder.

## 8.11.6

Released: 2023-12-28

### Changes

* Utilise `Illuminate\Filesystem\join_paths()` function.

## 8.11.5

Released: 2023-12-13

### Changes

* Update `user-factory.stub`

## 8.11.4

Released: 2023-11-27

### Changes

* Utilise PHP Attributes feature.

## 8.11.3

Released: 2023-11-06

### Changes

* Update skeleton to match v10.2.7.

## 8.11.2

Released: 2023-10-27

### Changes

* Adds missing preset option by @edersoares in https://github.com/orchestral/canvas/pull/29
* Replaces requests namespace correctly by @edersoares in https://github.com/orchestral/canvas/pull/28

## 8.11.1

Released: 2023-10-24

### Fixes

* Fixes `preset` command usage by @edersoares in https://github.com/orchestral/canvas/pull/27

## 8.11.0

Released: 2023-10-03

### Added

* Added support for `Illuminate\Console\MigrationGeneratorCommand`, available since Laravel 10.26.0.
* Add missing `cache:table` command.

## 8.10.1

Released: 2023-09-25

### Fixes

* Fixes `make:provider` generated namespace.

## 8.10.0

Released: 2023-09-20

### Added

* Added `make:user-model` and `make:user-factory` command.

## 8.9.0

Released: 2023-09-20

### Changes

* Complete revamp from Symfony Console to Illuminate Console.

## 8.8.0

Released: 2023-09-18

### Added

* Added support for `Illuminate\Console\Concerns\PromptsForMissingInput`.
* Add compatibility for `possibleModels()` and `possibleEvents()`.

## 8.7.0

Released: 2023-09-12

### Changes

* Utilize new `generatingCode()` method.

## 8.6.0

Released: 2023-09-12

### Changes

* Refactor generators.

## 8.5.2

Released: 2023-08-24

### Fixes

* Fixes unable to resolve Laravel's  application namespace.

## 8.5.1

Released: 2023-08-24

### Fixes

* Fixes `Class "Orchestra\Canvas\Canvas" not found`.

## 8.5.0

Released: 2023-08-22

### Added

* Add the ability to generate code for `workbench`.

## 8.4.1

Released: 2023-08-21

### Changes

* Allows `orchestra/canvas` to be used within `orchestra/testbench`

## 8.4.0

Released: 2023-08-20

### Changes

* Allow using Canvas code generator on Laravel by adding `CANVAS_FOR_LARAVEL=(true)`.
* Add additional generators from `canvas.yaml` when generating code for Workbench.

## 8.3.0

Released: 2023-08-19

### Added

* Add the ability to generate code for `workbench`.

## 8.2.0

Released: 2023-08-16

### Added

* Added support for `Illuminate\Console\Concerns\CreatesMatchingTest`.

### Changes

* Only override Laravel's commands under unit testing environments.

### Fixes

* Remove deprecated `--invokable` options on `make:rule` command.

## 8.1.3

Released: 2023-04-18

### Changes

* Update `request.stub` file.

## 8.1.2

Released: 2023-04-11

### Changes

* Update `console.stub` file.

## 8.1.1

Released: 2023-03-30

### Fixes

* Fixes compatibility with Testbench Core 8.1.0.

## 8.1.0

Released: 2023-03-16

### Added

* Added support for Laravel Command View Components.

## 8.0.1

Released: 2023-02-21

### Changes

* Update controllers stubs to remove PHP native return type declaration.

## 8.0.0

Released: 2023-02-14

### Changes

* Update support for Laravel Framework `v10`.
* Improves PHP native type declarations.

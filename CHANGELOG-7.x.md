# Changes for 7.x

This changelog references the relevant changes (bug and security fixes) done to `orchestra/canvas`.

## 7.12.0

Released: 2024-12-01

### Changes

* Support `Orchestra\Testbench\Console\Commander` changes.

## 7.11.1

Released: 2023-09-25

### Fixes

* Fixes `make:provider` generated namespace.

## 7.11.0

Released: 2023-09-20

### Added

* Added `make:user-model` and `make:user-factory` command.

## 7.10.0

Released: 2023-09-20

### Changes

* Complete revamp from Symfony Console to Illuminate Console.

## 7.9.0

Released: 2023-09-18

### Added

* Added support for `Illuminate\Console\Concerns\PromptsForMissingInput`.

## 7.8.0

Released: 2023-09-12

### Changes

* Utilize new `generatingCode()` method.

## 7.7.0

Released: 2023-09-12

### Changes

* Refactor generators.

## 7.6.2

Released: 2023-08-24

### Fixes

* Fixes unable to resolve Laravel's  application namespace.

## 7.6.1

Released: 2023-08-24

### Fixes

* Fixes `Class "Orchestra\Canvas\Canvas" not found`.

## 7.6.0

Released: 2023-08-22

### Added

* Add the ability to generate code for `workbench`.

## 7.5.0

Released: 2023-02-06

### Changes

* Add missing `Symfony\Component\Console\Attribute\AsCommand` attribute

### Fixes

* Fixes missing `--force` options on multiple generators.
* Fixes `--pest` not generating test case using `pest` stubs.

## 7.4.0

Released: 2023-01-05

### Changes

* Add `--singleton` to `make:controller` command.

## 7.3.0

Released: 2022-10-12

### Changes

* Update `make:notification` stubs to cover new `Illuminate\Mail\Mailables\Content` and `use Illuminate\Mail\Mailables\Envelope` feature.

## 7.2.1

Released: 2022-08-16

### Added

* Added `laravel/pint`.

## 7.2.0

Released: 2022-06-28

### Changes

* Add `--inbound` to `make:cast` command.
* Add `--invokable` to `make:rule` command.

## 7.1.0

Released: 2022-04-02

### Added

* Added `--morph-pivot` options to `make:model` command.

### Fixes

*  Fix `make:seeder` command nested namespace and class name problem.

## 7.0.0

Released: 2022-02-08

### Changes

* Update support to Laravel Framework `v9`.
  - Generate anonymous migration by default.
  - Improves generic type for `factory.stub`.

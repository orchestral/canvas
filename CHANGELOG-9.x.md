# Changes for 9.x

This changelog references the relevant changes (bug and security fixes) done to `orchestra/canvas`.

## 9.3.0

Released: 2026-12-18

### Changes

* Update minimum support for Laravel Framework v11.45.0+. ([v11.43.0...v11.45.0](https://github.com/laravel/framework/compare/v11.43.0...v11.45.0))
* Update minimum support for Testbench Core v9.12.0+. ([v9.11.0...v9.12.0](https://github.com/orchestral/testbench-core/compare/v9.11.0...v9.12.0))

## 9.2.2

Released: 2025-02-19

### Changes

* Use `orchestra/sidekick`.

## 9.2.1

Released: 2025-01-25

### Changes

* Bump `orchestra/canvas-core` to `9.1.+`.
* Use `phpstan/phpstan` v2.0.

## 9.2.0

Released: 2024-12-01

### Changes

* Support `Orchestra\Testbench\Console\Commander` changes.

## 9.1.3

Released: 2024-10-02

### Added

* Add `make:job-middleware` command

## 9.1.2

Released: 2024-09-24

### Changes

* Supports PHP 8.4.
* Update tests to match Laravel Framework.

## 9.1.1

Released: 2024-08-06

### Changes

* Improvements to `make:mail` command based on Laravel Framework v11.20.

## 9.1.0

Released: 2024-07-16

### Added

* Improves `preset` command using Laravel Prompts.

### Fixes

* Fixes compatibility on `ComponentMakeCommand`.

## 9.0.3

Released: 2024-06-18

### Changes

* Improves `make:user-model` command when `laravel/sanctum` is not installed.

## 9.0.2

Released: 2024-03-28

### Fixes

* Fixes Canvas CLI resolving Illuminate commands instead of overrides from Canvas.

## 9.0.1

Released: 2024-03-21

### Fixes

* Fixes hidden `make:migration` command from Canvas CLI.
* Support `AsCommand` aliases usage.

## 9.0.0

Released: 2024-03-12

### Added

* Added the following commands:
  - `make:class`
  - `make:enum`
  - `make:interface`

### Changes

* Support for Laravel Framework 11.

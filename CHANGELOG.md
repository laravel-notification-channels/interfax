# Changelog

All notable changes to the `InterFAX notification channel` will be documented in this file.

## 8.0.0 - 2026-06-19

- Added support for Laravel 13
- Dropped support for Laravel 11
- Added PHP 8.5 to workflow matrices

## 7.0.0 - 2025-03-20

- Added support for Laravel 12
- Dropped support for Laravel 10

## 6.0.0 - 2024-12-16

- The \__construct method override in `\NotificationChannels\Interfax\Exceptions\CouldNotSendNotification` was removed. The `CouldNotSendNotification::serviceRespondedWithAnError` static method should be used instead of instantiating the exception directly.

## 5.0.0 - 2024-10-08

- Bumped PHPStan to level 8
- Added more typing to method signatures

## 4.0.0 - 2024-04-02

- Added support for PHP 8.3 and Laravel 11
- Dropped support for PHP 8.0 and Laravel 9

## 3.0.0 - 2023-02-24

- Add Laravel 10 support
- Drop support for EOL versions of PHP (7.2-7.4) & Laravel (6.x, 7.x, 8.x)
- Add stronger typing based on recommendations from PHPStan

## 2.4.0 - 2022-04-12

- Add Laravel 9 support

## 2.3.0 - 2022-01-18

- Add functionality for overriding default file size where fax documents start chunking

## 2.2.0 - 2022-01-04

- Add support for PHP 8.0 & 8.1
- Improve error handling
- Add `addMetadata` method to add array of data to be used for error logging purposes

## 2.1.1 - 2021-05-12

- Prevent API limit requests with updates to status polling
- Update exception handling for better error messages from InterFAX client

## 2.1.0 - 2020-11-10

- Add Laravel 8 support

## 2.0.0 - 2020-07-15

- Add support for Laravel 7.x
- Drop support for Laravel 5.8
- Add package autodiscovery

## 1.0.0 - 2020-01-08

- Initial release
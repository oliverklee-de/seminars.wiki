# Work packages

## 1 Site package V4.0.0

No dependencies.

## 2 [PHPUnit 6.5.16 with support for PHP 7.4](https://github.com/oliverklee/ext-phpunit/milestone/5)

No dependencies.

## 3 [PHPUnit 7.5.22 with support for PHP 7.4](https://github.com/oliverklee/ext-phpunit/milestone/6)

Depends on 2.

## 4 [oelib 3.2.0 with cleanup, and bug fixes, namespaced classes](https://github.com/oliverklee/ext-oelib/milestone/1)

No dependencies.

## 5 oelib 4.0.0 with support for TYPO3 V10, removed V8 compatibility, PHP >= 7.2

Depends on 4.

## 6 rn_base and mkforms with support for PHP 7.4

No dependencies.

- [pull request for rn_base](https://github.com/digedag/rn_base/pull/201)
- [pull request for mkforms](https://github.com/DMKEBUSINESSGMBH/typo3-mkforms/pull/113)

## 7 [onetimeaccount 4.2.0 with support for PHP 7.4](https://github.com/oliverklee/ext-onetimeaccount/milestone/1)

Depends on 6.

## 8 [seminars 3.3.0 with support for PHP 7.4](https://github.com/oliverklee/ext-seminars/milestone/15)

Depends on 2, 3, 6.

## 9 seminars 3.4.0 with bug fixes and a dependency on oelib 3.2.0

Depends on 1, 4, 8.

This is a transitional release to allow upgrading the extensions without having to temporarily uninstall anything.

## 10 Rewrite feuserextrafields for TYPO3 V9 and V10

Depends on 1.

## 11 seminars with support for TYPO3 V10, removed V8 compatibility, PHP >= 7.2

Depends on 1, 4, 9, 10.

## 12 Rewrite onetimeaccount with Extbase/Fluid for TYPO3 V9 and V10

(not financed yet)
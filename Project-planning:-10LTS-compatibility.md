# Work packages

## 1 Site package V3.1.0 and V4.0.0

### 1.1 ~~[3.1.0: Bug fixes, cleanup, PHP 8 compatibility](https://github.com/oliverklee/typo3-devsite/milestone/3)~~

Status: done

No dependencies.

### 1.2 [4.0.0: Add support for TYPO3 10LTS, drop support for TYPO3 8LTS and PHP <= 7.2](https://github.com/oliverklee/typo3-devsite/milestone/1)

Status: in progress

Depends on 1.1.

## 2 ~~[PHPUnit 6.5.16 with support for PHP 7.4](https://github.com/oliverklee/ext-phpunit/milestone/5)~~

Status: done

No dependencies.

## 3 ~~[PHPUnit 7.5.22 with support for PHP 7.4](https://github.com/oliverklee/ext-phpunit/milestone/6)~~

Status: done

Depends on 2.

## 4 ~~[oelib 3.2.0 and 3.3.0 with cleanup, and bug fixes, namespaced classes](https://github.com/oliverklee/ext-oelib/milestone/1)~~

Status: done

No dependencies.

## 5 [oelib 4.0.0: add support for TYPO3 V10, drop V8 support, require PHP >= 7.2](https://github.com/oliverklee/ext-oelib/milestone/2)

Status: not started

Depends on 4.

## 6 ~~rn_base and mkforms with support for PHP 7.4~~

Status: done

No dependencies.

- [pull request for rn_base](https://github.com/digedag/rn_base/pull/201)
- [pull request for mkforms](https://github.com/DMKEBUSINESSGMBH/typo3-mkforms/pull/113)

## 7 ~~[onetimeaccount 4.2.0 with support for PHP 7.4](https://github.com/oliverklee/ext-onetimeaccount/milestone/1)~~

Status: done

Depends on 6.

## 8 ~~[seminars 3.3.0 with support for PHP 7.4](https://github.com/oliverklee/ext-seminars/milestone/15)~~

Status: done

Depends on 2, 3, 6.

## 9 [seminars 3.4.0 with bug fixes and a dependency on oelib 3.3.0](https://github.com/oliverklee/ext-seminars/milestone/16)

Status: in progress

Depends on 1, 4, 8.

## 10 [Rewrite feuserextrafields for TYPO3 V9 and V10](https://github.com/oliverklee/ext-feuserextrafields/milestone/1)

(Please do not take any tasks in this project. I'll do them myself. Thanks!)

Status: not started

Depends on 1.

## 11 [seminars 4.0.0, drop V8 compatibility, PHP >= 7.2](https://github.com/oliverklee/ext-seminars/milestone/10)

This is the release with the breaking changes.

Status: not started

Depends on 1, 4, 9.

## 12 [seminars 4.1.0: Add support for TYPO3 10LTS](https://github.com/oliverklee/ext-seminars/milestone/14)

Also add 10LTS compatibility to the mkforms extension.

Status: not started

Depends on 5, 10, 11.

## 13 Rewrite onetimeaccount with Extbase/Fluid for TYPO3 V9 and V10

Status: not started

Depends on 1, 3, 5, 10.
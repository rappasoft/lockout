---
title: Installation
weight: 5
---

You can install the package via composer:

```bash
composer require rappasoft/lockout
```

## Version Compatibility

| Laravel | Lockout |
|:--------|:--------|
| 6.x     | 1.x     |
| 7.x     | 2.x     |
| 8.x     | 3.x     |
| 9.x     | 4.x     |
| 10.x    | 5.x     |
| 11.x    | 6.x     |
| 12.x    | 6.x     |
| 13.x    | 6.1+    |

Lockout 6 requires PHP 8.2 or higher. Laravel 13 requires PHP 8.3 or higher.

Use the latest patched Laravel 12 or 13 release with a [supported PHP version](https://www.php.net/supported-versions.php). CI tests Laravel 12 on PHP 8.2–8.5 and Laravel 13 on PHP 8.3–8.6.

Laravel 11 remains compatible but has reached the end of [security support](https://laravel.com/docs/releases#support-policy). CI no longer tests it. If Composer blocks installation on Laravel 11, upgrade Laravel and keep Composer's security checks enabled.


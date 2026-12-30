<p align="center">
  <img src="https://raw.githubusercontent.com/luyadev/luya/master/docs/logo/luya-logo-0.2x.png" alt="LUYA Logo"/>
</p>

# LUYA Kickstarter Application

[![LUYA](https://img.shields.io/badge/Powered%20by-LUYA-brightgreen.svg)](https://luya.io)
[![Total Downloads](https://poser.pugx.org/luyadev/luya-kickstarter/downloads)](https://packagist.org/packages/luyadev/luya-kickstarter)
[![License](https://poser.pugx.org/luyadev/luya-kickstarter/license)](https://packagist.org/packages/luyadev/luya-kickstarter)

> **Attention:** This template uses Bootstrap 3.

[LUYA](https://github.com/luyadev/luya) is a [Yii 2 PHP Framework](https://github.com/yiisoft/yii2) wrapper which provides out of the box functions like an **administration interface**, a beautiful looking **content management system**, **payment** modules, **agency workflows** and other tools to develop your website pretty fast!

![LUYA Admin](https://raw.githubusercontent.com/luyadev/luya-module-admin/master/luya_admin.png)

### Installation

You need PHP 8.2 or newer with `pdo_mysql`, [Composer](https://getcomposer.org) and an empty MySQL database. This installs LUYA with admin 6 and CMS 5.

```sh
composer create-project luyadev/luya-kickstarter:^1.0
cd luya-kickstarter
```

Composer creates two files which are not in Git: `configs/env.php` with the settings of this computer and `configs/cookie-key.php` with a random `cookieValidationKey`. After a `git clone` or with `--no-scripts` they are missing: from the project root, run `composer install`, then `composer run-script post-create-project-cmd`. Every installation needs its own key, all webservers of one installation need the same.

Enter your database in `configs/env.php` (not in `configs/config.php`, that file is in Git), then run:

```sh
./vendor/bin/luya migrate
./vendor/bin/luya import
./vendor/bin/luya admin/setup
```

Point your webserver to the folder `public_html` and let it send all addresses without a file to `index.php` (for Apache, `.htaccess` does it). The administration is at `/admin`.

On a live website, `configs/env.php` must return `\luya\Config::ENV_PROD`, with the database of that server. `ENV_LOCAL` opens the debug toolbar and the code generator Gii to everybody. `ENV_PROD` accepts HTTPS requests only.

#### Docker

`docker-compose.yml` is for your own computer only, its passwords are public. The database in `configs/config.php` already fits. Wait until MySQL has started before you run `migrate`.

```sh
docker compose up -d
docker compose exec luya_web ./vendor/bin/luya migrate
docker compose exec luya_web ./vendor/bin/luya import
docker compose exec luya_web ./vendor/bin/luya admin/setup
```

Then open `http://localhost:8080`.

#### More

+ [Guide: how to install](https://luya.io/guide/installation/)
+ [Guide: how to upgrade an existing website](https://luya.io/guide/installation/upgrade)

### Questions and Problems

If you have any questions or problems, don't hesitate to create a [new issue](https://github.com/luyadev/luya/issues/new) on the project repository.

+ [Issues on GitHub](https://github.com/luyadev/luya/issues)
+ [Ask us in Gitter](https://gitter.im/luyadev/luya)

#### Contribution

We are always looking for people who share their thoughts, code and problems with us. Below the links to the contribution guides:

[Help us building LUYA](https://luya.io/guide/dev/collaboration)

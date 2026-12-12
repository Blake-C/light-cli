# General CLI

This repository contains general command line tools for local web development. This repo is not meant and should never be used in a production environment.

## Linux:

- alpine:3.25.0

## CLI User:

- **User**: webdev
- **Password**: root

## Packages

| Package      | Version  |
| ------------ | -------- |
| php          | v8.4.28  |
| node         | v26.15.0 |
| npm          | v12.2.3  |
| pnpm         | v12.27.0 |
| zsh          | v5.9.2   |
| browser-sync | v3.0.4   |
| composer     | v2.11.4  |
| wp-cli       | v3.0.1   |
| mysql-client | v11.8.10 |
| imagemagick  | v7.1.2   |

## PHP extensions

The image has the extensions that wp-cli, Drush, the Joomla CLI installer, and the Composer installs for Laravel, Symfony, CodeIgniter, CakePHP, Craft CMS, Statamic, and Grav need. Craft CMS requires bcmath, and Laravel uses pdo_sqlite for its default database and its test suite. Drupal CMS 2 requires pdo_pgsql through its amazee.io AI provider, which Composer checks when it installs the project.

- bcmath
- ctype
- curl
- dom
- exif
- fileinfo
- gd
- iconv
- imagick
- intl
- mbstring
- mysqli
- openssl
- pcntl
- pdo
- pdo_mysql
- pdo_pgsql
- pdo_sqlite
- phar
- posix
- redis
- session
- simplexml
- sodium
- sqlite3
- tokenizer
- xml
- xmlreader
- xmlwriter
- zip

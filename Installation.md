You can install QuickyPHP in two different ways: Using [Composer](https://getcomposer.org/) or manually. You need to use PHP >=7.4.

We recommend the installation via Composer:
```bash
$ composer create-project david-prv/quickyphp
$ composer install --no-dev
```

In case you run into any trouble with your system requirements (e.g. when it comes to php extensions), use the --ignore-platform-reqs tag. The --no-dev tag should be used, if you don't want to install all development requirements, like PHPUnit, which is not required at all for production. In case you want to use the create-project command with a release, that is not marked as at least stable yet (this will most likely be the case for any pre-alpha, ...), use the additional tag -s dev.

Or install it manually:

```bash
$ git clone https://github.com/david-prv/quickyphp.git
$ composer install --no-dev
```
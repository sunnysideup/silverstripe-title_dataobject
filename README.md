# Silverstripe title dataobject module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-title_dataobject.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-title_dataobject)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-title_dataobject/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-title_dataobject/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-title_dataobject/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-title_dataobject?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/title_dataobject/version)](https://packagist.org/packages/sunnysideup/title_dataobject)
[![License](https://poser.pugx.org/sunnysideup/title_dataobject/license)](https://packagist.org/packages/sunnysideup/title_dataobject)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/title_dataobject/d/monthly)](https://packagist.org/packages/sunnysideup/title_dataobject)


## TL;DR

### Usage

```php


use Sunnysideup\TitleDataObject\Model\TitleDataObject;

/**
 * use MyListEntry::find_or_make('Title');
 */
class MyListEntry extends TitleDataObject
{


}

```

OR

```php

use Sunnysideup\TitleDataObject\Traits\FindOrCreate;

class TopicPage extends Page
{
    use FindOrCreate;
}

```

## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/title_dataobject
```

### Configuration



In the `_config` folder you will find the `title_dataobject.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `title_dataobject.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).

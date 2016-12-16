There are often times where your code breaks when moving to live server. One of the causes could be different PHP version. 

In this writing, we will guide you on how to do compatibility test with command line. I assume you have local server like WAMP or XAMPP installed.

## Installation

1. Download [Composer](https://getcomposer.org/Composer-Setup.exe) and install it.
1. Open console (command prompt) and type `composer global require "squizlabs/php_codesniffer=2.*"`
1. Go to your Composer folder in `C:\Users\yourname\AppData\Roaming\Composer`, then proceed to `.\vendor\squizlabs\php_codesniffer\CodeSniffer\Standards`.
1. Download the latest version of [PHP Compatibility](https://github.com/wimg/PHPCompatibility/releases) and extract it to that Standards folder. Rename the folder to `PHPCompatibility`
1. Test whether it's successfully installed by typing `phpcs -i` which should show PHPCompatibility in the list.

```
> phpcs -i
The installed coding standards are MySource, PEAR, PHPCompatibility, PHPCS, PSR1, PSR2, Squiz and Zend
```

## How to Run

1. Open console in the folder right before your project directory (Hold SHIFT + Left-click on the parent directory).
1. For example you want to test "my-app" folder on PHP 5.3, type `phpcs --standard=PHPCompatibility my-app --runtime-set testVersion 5.3`
1. Done, if there's problem with your code, it will show it in table format like:

```
> phpcs --standard=PHPCompatibility my-app --runtime-set testVersion 5.3

FILE: ...uments\my-app\test.php
----------------------------------------------------------------------
FOUND 1 ERROR AFFECTING 1 LINE
----------------------------------------------------------------------
 7 | ERROR | Function array dereferencing is not present in PHP
   |       | version 5.3 or earlier
----------------------------------------------------------------------

Time: 47ms; Memory: 5Mb
```
[Multisite](https://codex.wordpress.org/Create_A_Network) is a convenient way to manage different sites that shared the same theme or plugin. Here's some **tips** to improve the experience:

## Fix can't login due to Cookie problem

Sometimes you can't login to new sites due to cookie problem. Adding this code to **wp-config** will fix it:

```php
// wp-config.php

define('ADMIN_COOKIE_PATH', '/');
define('COOKIE_DOMAIN', '');
define('COOKIEPATH', '');
define('SITECOOKIEPATH', '');
```

## Different Admin Color for each Site

Helps reminding you which site you are editing right now.

```php
// functions.php

add_filter('get_user_option_admin_color', 'my_change_admin_color');

function my_change_admin_color($color) {
  switch(get_current_blog_id() ) {
    case 2:
      return 'midnight';
    default:
      return $color;
  }
}
```

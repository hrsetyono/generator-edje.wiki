[Multisite](https://codex.wordpress.org/Create_A_Network) is a convenient way to manage different sites that shared the same theme or plugin. Here's some **tips** to improve the experience:

## Fix ERROR: Cookies are Blocked when signing in

![Cookies are Blocked](https://cdn.pixelstudio.id/wp/wp-login-error-cookie.png)

Sometimes you can't login to new sites due to cookie problem. Adding this code to **wp-config** will fix it:

```php
// wp-config.php

define('ADMIN_COOKIE_PATH', '/');
define('COOKIE_DOMAIN', '');
define('COOKIEPATH', '');
define('SITECOOKIEPATH', '');
```

## Fix redirect loop after login

This issue sometimes arise after you copy a multisite to Local or Live installation.

Luckily the solution is very easy: Clear your cookies.

Here's how you do it in Chrome:

1. Open DevTools (F12) in the troubling site.
1. Click "Application" tab.
1. Look for "Cookies" in the sidebar, expand it and you will see your site's name.
1. Right-click on it and choose "Clear".

Done!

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

## Fix can't change User Roles

This bug happened when you use site duplicator plugin. Follow these steps to fix it:

1. Go into your database.
1. Check `wp_blogs` table and look for your Multisite Blog ID . I will use 99 as an example.
1. Go to this table: wp_##_options (wp_99_options) — you will have a table for each blog
1. Find the record where option_name = wp_user_roles
1. Change the text wp_user_roles to wp_##_user_roles ("wp_99_user_roles")

## Set Site-Not-Found URL

When someone visits a subdomain that doesn't exists, WordPress will redirect them to Signup page.

To change where user is redirected to, add this snippet in **wp-config.php**:

```php
define( 'NOBLOGREDIRECT', 'http://mysite.com/' );
```

Then add this in **functions.php** to prevent redirecting 404 page to NOBLOGREDIRECT url.

```php
remove_action( 'template_redirect', 'maybe_redirect_404' );
```
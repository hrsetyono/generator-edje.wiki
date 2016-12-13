Google provides PageSpeed tool to measure how fast your site loads. The score ranges from 0-100, bigger means faster and will rank better on Google Search.

Achieving 100 can be impossible depending on your site setup. Score of 85+ is enough to be considered "fast" by Google.

Here are what you can do to improve your WordPress PageSpeed score:

## Move JavaScript to Footer

JavaScritp should be put at footer so it loads last. But by default, WordPress added some scripts like [jQuery](https://jquery.com/) up top. Use these snippets to move them below:

```php

add_action('wp_enqueue_scripts', 'my_enqueue_script', 100);
function my_enqueue_script() {
  wp_deregister_script('jquery');
  wp_deregister_script('jquery-migrate');
  wp_enqueue_script('jquery', includes_url('/js/jquery/jquery.js'), false, false, true);
  wp_enqueue_script('jquery-migrate', includes_url('/js/jquery/jquery-migrate.min.js'), array('jquery'), false, true);
}
```

**Warning**: Some plugins like the infamous [Jetpack](https://wordpress.org/plugins/jetpack/), requires jQuery to be at the top. So in this case, don't put that snippet.

## Add Expiry Header to htaccess

Open your .htaccess file (in your root directory) and add the snippets below.

```
## Prevent Slow Cache
Header unset Pragma
FileETag None
Header unset ETag

## Set Browser Cache to 1 month
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType image/jpg "access 1 year"
  ExpiresByType image/jpeg "access 1 year"
  ExpiresByType image/gif "access 1 year"
  ExpiresByType image/png "access 1 year"
  ExpiresByType text/css "access 1 month"
  ExpiresByType text/html "access 1 month"
  ExpiresByType application/pdf "access 1 month"
  ExpiresByType text/x-javascript "access 1 month"
  ExpiresByType application/x-shockwave-flash "access 1 month"
  ExpiresByType image/x-icon "access 1 year"
  ExpiresDefault "access 1 month"
</IfModule>
```

## Install Optimization Plugins

1. [WP Super Cache](https://wordpress.org/plugins/wp-super-cache/) - Simple cache plugin to create static copy of your site.

1. [Autoptimize](https://wordpress.org/plugins/autoptimize/) - (Optional) Minify your code and optimize the CSS for "above the fold" content. After installing, tick all three optimize options.
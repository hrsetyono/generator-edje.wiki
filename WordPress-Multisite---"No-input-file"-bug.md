In a Multisite installation, you might encounter one of your site showing blank page with "No input file specified" text.

Below are known causes of this bug.

## 1. Wrong HTAccess configuration

Check the file and make sure it's not corrupted. The correct one are:

**SUBDOMAIN Multisite** (site2.example.com)

```
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]

# add a trailing slash to /wp-admin
RewriteRule ^wp-admin$ wp-admin/ [R=301,L]

RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^(wp-(content|admin|includes).*) $1 [L]
RewriteRule ^(.*\.php)$ wp/$1 [L]
RewriteRule . index.php [L]
```

**SUBDIRECTORY Multisite** (example.com/site2)

```
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]

# add a trailing slash to /wp-admin
RewriteRule ^([_0-9a-zA-Z-]+/)?wp-admin$ $1wp-admin/ [R=301,L]

RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(wp-(content|admin|includes).*) $2 [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(.*\.php)$ $2 [L]
RewriteRule . index.php [L]
```

## 2. Wildcard Record Bugged

This bug usually happened when you rename a multisite into another domain. For example changing `site2.example.com` to `mysite.com`.

Do the following to fix this:

1. Go to your hosting's admin panel.
1. Delete the wildcard subdomain (such as `*.example.com`).
1. Readd it.

That's all! You just need to wait a few minute for the changes to be applied.

> **NOTE**: Renaming multisite will also cause Cookie problem, [Read here for the fix](https://github.com/hrsetyono/generator-edje/wiki/WordPress-Multisite#fix-cant-login-due-to-cookie-problem)
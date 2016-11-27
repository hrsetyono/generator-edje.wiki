Enable the use of Password-protected post by adding the code below. You don't need to add this if you're using **Edje WordPress** plugin.

```php
// functions.php

add_filter('timber/post/content/show_password_form_for_protected', function($maybe_show) {
  return true;
});
```

That's it!

### Customize the Password Form

Add this filter to specify which template to render. Note that password form only replace `{{ post.content }}` part.

```php
// functions.php

add_filter('timber/post/content/password_form', function($form, $post){
  return Timber::compile('password-form.twig', array('post' => $post));
}, 10, 2);
```

```twig
{# views/password-form.twig #}

<form action="{{ site.link }}/wp-login.php?action=postpass" class="post-password-form" method="post">
  <p>Fill in your password to access our content. Contact Us for help.</p>

  <p>
    <label for="pwbox-{{ post.id }}">Password: <input name="post_password" id="pwbox-{{ post.id }}" type="password" maxlength="20">
    </label>
    <input type="submit" name="Submit" value="Enter">
  </p>
</form>
```
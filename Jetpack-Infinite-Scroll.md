## Jetpack Infinite Scroll

Infinite Scroll (auto-load post when scrolling) can be done very easily using [Jetpack](https://jetpack.com/support/infinite-scroll/) plugin. But it won't work outside the box with our theme. Here's what you should add to use it:

1. Install and Activate Jetpack's Infinite Scroll module

1. Add ID to [Posts Wrapper](https://github.com/hrsetyono/generator-edje/blob/master/templates/wordpress/views/index.twig#) and [Main Footer](https://github.com/hrsetyono/generator-edje/blob/master/templates/wordpress/views/layout.twig).

  ```twig
{# index.twig #}
<h-row class="post-row">
<h-column class="post-col" id="content">
...


{# layout.twig #}
<footer class="main-footer" id="main-footer">
...
```

1. Add theme support and the function to render scrolled posts. This assumes you haven't modified "[_posts.twig](https://github.com/hrsetyono/generator-edje/blob/master/templates/wordpress/views/partials/_posts.twig)". As long as it only contans the **for** loop, it should work.

  ```php
  // functions.php

  add_theme_support('infinite-scroll', array(
    'footer' => 'main-footer',
    'container' => 'content',
    'render' => 'my_infinite_scroll_render',
    'posts_per_page' => false
  ) );

  function my_infinite_scroll_render() {
    $context = array('posts' => Timber::get_posts() );
    Timber::render('partials/_posts.twig', $context);
  }
  ```

Parameters:

- **footer** - Footer's ID to create fixed footer since you won't be able to see the real one due to auto-load.
- **container** - Posts Container's ID to specify where to add new posts.
- **render** - The function called to render the new posts.
- **posts_per_page** - Optional. If not specified, Jetpack will override your "posts_per_page" to 7.

Done! Now try scrolling in your posts list.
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

1. Add theme support and the function to render scrolled posts.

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

1. 
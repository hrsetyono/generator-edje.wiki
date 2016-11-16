Infinite Scroll (auto-load post when scrolling) can be done very easily using [Jetpack](https://jetpack.com/support/infinite-scroll/) plugin. But it won't work outside the box with our theme. Here's what you need to modify:

1. Install and Activate Jetpack's Infinite Scroll module.

1. Set your Post container's ID to "**content**". The container is the direct parent of your loop.

1. Add theme support and the function to render scrolled posts. This assumes you haven't modified "[_posts.twig](https://github.com/hrsetyono/generator-edje/blob/master/templates/wordpress/views/partials/_posts.twig)". As long as it only contans the **for** loop, it should work.

  ```php
  // functions.php

  add_theme_support('infinite-scroll', array(
    'footer' => 'main-footer',
    'render' => 'my_infinite_scroll_render',
    'posts_per_page' => false
  ) );

  function my_infinite_scroll_render() {
    $context = array('posts' => Timber::get_posts() );
    Timber::render('partials/_posts.twig', $context);
  }
  ```

Parameters:

- **footer** - ID of your Footer. A fixed footer will be generated that follow your footer's width.
- **render** - The function called to render the new posts.
- **posts_per_page** - Optional. If not specified, Jetpack will override your "posts_per_page" to 7.

Done! Now try scrolling in your posts list.

## Advanced Usage

### Create Custom Footer

Add extra parameter to the "theme_support" code.

```php
add_theme_support('infinite-scroll', array(
  ...
  'footer_callback' => 'my_infinite_scroll_footer', 
  ...
) );

function my_infinite_scroll_footer() {
  Timber::render('_footer.twig');
}
```
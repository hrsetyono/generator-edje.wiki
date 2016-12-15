## Disable Comments on Carousel

By default, Jetpack added Comment form on each image in Carousel. Most of the time you don't want this, so add these snippets on your "functions.php":

```php
// functions.php

add_filter('comments_open', 'filter_media_comment_status', 10 , 2);
function filter_media_comment_status($open, $post_id) {
  $post = get_post($post_id);
  if($post->post_type == 'attachment') {
    return false;
  }
  return $open;
}
```
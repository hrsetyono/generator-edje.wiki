Not many people knew that WordPress has this READ MORE separator:

![Read More tag in WordPress](http://cdn.setyono.net/edje-generator/edje-readmore.jpg)

The implementation of that tag depends on the theme. Here's a simple way to implement it yourself:

```php
// functions.php

add_filter( 'the_content', 'read_more_content' );
add_filter( 'acf_the_content', 'read_more_content' );

function read_more_content( $content ) {
    $readmore_index = strpos( $content, '<!--more-->' );

    if( $readmore_index ) {
      $before_readmore = substr( $content, 0, $readmore_index );
      $after_readmore = substr( $content, $readmore_index );

      $content = $before_readmore . '<a class="toggle-readmore">Read More »</a>' .  '<div class="post-readmore">' . $after_readmore . '</div>';
    }

    return $content;
  }
```

The code above will: (1) detect whether your content has the READ MORE tag, (2) split the content, (3) wrap it with custom div, (4) add the Read More link.

Simple.

Now onto the CSS and JS:

```css
.post-readmore {
  display: none;
}

.post-readmore.post-readmore--active {
  display: block;
}
```

```js
jQuery( '.toggle-readmore' ).on( 'click', function() {
  // change the closest() to the article wrapper
  $( this ).closest( 'div' ).find( '.post-readmore' ).addClass( 'post-readmore--active' );
  $( this ).hide();
});
```

Now when you click the "Read More" link, it will show the hidden content.
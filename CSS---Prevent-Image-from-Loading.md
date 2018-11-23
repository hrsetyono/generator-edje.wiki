> Source: https://timkadlec.com/2012/04/media-query-asset-downloading-results/

It's a good practice to create separate image for Desktop and Mobile banner. You might code it like this:

```html
<div class="banner-wrapper">
  <img src="/img/desktop-banner.jpg" class="desktop-banner">
  <img src="/img/desktop-banner.jpg" class="mobile-banner">
</div>
```

Then you use `display: none;` and media query to hide accordingly. But that doesn't prevent both images from being loaded.

You **can't prevent an `<img>` tag** from being loaded via CSS. But you can by using these tricks with background-image

## 1. Wrap both in media query

```scss
.desktop-banner {
  @include above( s ) {
    background-image: url( '/img/desktop-banner.jpg' );
  }
}

.mobile-banner {
  @include below( s ) {
    background-image: url( '/img/mobile-banner.jpg' );
  }
}
```

If the desktop banner isn't inside media query, it will still load.

## 2. Hide the Parent Container

This way, you need to create a parent container for each banner first:

```html
<div class="banner-wrapper">
  <div class="hide-for-s">
    <img src="/img/desktop-banner.jpg" class="desktop-banner">
  </div>
  <div class="hide-for-l">
    <img src="/img/desktop-banner.jpg" class="mobile-banner">
  </div>
</div>
```

```scss
.hide-for-s {
  @include below(s) { display: none; }
}

.hide-for-l {
  @include above(s) { display: none; }
}
```

If you hide the `.desktop-banner` instead of the wrapper, the image will still load.
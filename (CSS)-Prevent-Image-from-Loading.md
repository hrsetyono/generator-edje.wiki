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

```html
<div class="banner-wrapper">
  <div class="desktop-banner"></div>
  <div class="mobile-banner"></div>
</div>
```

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
    <div class="desktop-banner"></div>
  </div>
  <div class="hide-for-l">
    <div class="mobile-banner"></div>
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

## 3. Set Background Image to "none"

This is useful when you set the background with inline style and don't want to create a wrapper.

```html
<div class="banner-wrapper">
  <div style="background-image: url('/img/desktop-banner.jpg');" class="desktop-banner"></div>
  <div style="background-image: url('/img/mobile-banner.jpg');" class="mobile-banner"></div>
</div>
```

```scss
.desktop-banner {
  @include below( s ) {
    background-image: none !important; // need !important to override inline css
  }
}

.mobile-banner {
  @include above( s ) {
    background-image: none !important;
  }
}
```
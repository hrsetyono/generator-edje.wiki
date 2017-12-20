### [iPhone] Bouncing Scroll Effect

If you have element that can scroll, add these CSS to allow native "bounce" effect when reaching the end:

```css
.my-wrapper {
  overflow: auto;
  -webkit-overflow-scrolling: touch;
  -webkit-backface-visibility: hidden;
}
```
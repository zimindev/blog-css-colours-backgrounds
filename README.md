# CSS Colours, Backgrounds and Gradients 🌈

![CSS Colours, Backgrounds and Gradients](cover.png)

> HEX, RGB, HSL and transparency, background images with cover, linear, radial and conic gradients, and text contrast.

📖 Read on the blog: [blog.zimin.dev/css-colours-backgrounds-and-gradients](https://blog.zimin.dev/css-colours-backgrounds-and-gradients/)

▶️ Live demo: [zimindev.github.io/blog-css-colours-backgrounds](https://zimindev.github.io/blog-css-colours-backgrounds/)

Hi, friends! Today we'll look at how to write colours in CSS, how to work with background images and how to draw gradients without a graphics editor.

## One colour, several notations

```css
.hex  { color: #1f6feb; }
.rgb  { color: rgb(31 111 235); }
.hsl  { color: hsl(216 84% 52%); }   /* approximately the same blue */

/* 50% transparency */
.rgb-half { color: rgb(31 111 235 / 50%); }
.hex-half { color: #1f6feb80; }
```

HSL is handy for making shades by hand: hue, saturation, lightness. Change only the last number and you get a lighter or darker version.

```css
.button        { background: hsl(216 84% 45%); }
.button:hover  { background: hsl(216 84% 38%); }
.button:active { background: hsl(216 84% 32%); }
```

## opacity is not the same as a transparent background

```css
/* the whole block fades, including the text */
.faded { opacity: 0.5; }

/* only the background is transparent, the text stays clear */
.glass { background: rgb(255 255 255 / 50%); }
```

## Background image

```css
.hero {
  background-color: #0d1117; /* shown while the image loads */
  background-image: url("/img/hero.webp");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
```

`cover` fills the whole block and may crop the image. `contain` shows the whole image but may leave empty space.

## Gradients

```css
.linear {
  background: linear-gradient(135deg, #1f6feb, #8957e5);
}

.radial {
  background: radial-gradient(circle at top left, #2ea043, #0d1117 70%);
}

/* a simple pie chart: 65% */
.pie {
  width: 120px;
  aspect-ratio: 1;
  border-radius: 50%;
  background: conic-gradient(#2ea043 65%, #d0d7de 0);
}
```

## Dark overlay on a photo

You can list several backgrounds separated by commas. The first one is on top, so white text over a photo becomes readable:

```css
.banner {
  color: #fff;
  background:
    linear-gradient(rgb(0 0 0 / 60%), rgb(0 0 0 / 60%)),
    url("/img/banner.webp") center / cover no-repeat;
}
```

## Check the contrast

According to WCAG level AA, normal text needs a contrast ratio of at least 4.5:1 against its background, and large text at least 3:1. The colour picker in Chrome DevTools shows this ratio.

Read more: [CSS colors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors) and [CSS backgrounds and borders](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_backgrounds_and_borders) on MDN.

## Code examples

All snippets from the article as separate files:

- [01-one-colour-several-notations.css](examples/01-one-colour-several-notations.css)
- [02-one-colour-several-notations.css](examples/02-one-colour-several-notations.css)
- [03-opacity-is-not-the-same-as-a-transparent-back.css](examples/03-opacity-is-not-the-same-as-a-transparent-back.css)
- [04-background-image.css](examples/04-background-image.css)
- [05-gradients.css](examples/05-gradients.css)
- [06-dark-overlay-on-a-photo.css](examples/06-dark-overlay-on-a-photo.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)

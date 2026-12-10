---
title: Boxes and borders
date: 2026-12-10
summary: 'Fun with CSS `border-shape` and fallbacks on the (new) old family website.'
tags:
  - CSS
  - design
---

Recently I updated [the family website](https://erikanderica.org). Erica and I had a lovely photo shoot with our friend Kendra Henseler of [Summer Street Photography](https://www.summerstreetphotography.com/), and in a recent "midlife crisis" impulse, the two of us got matching tattoos of the regular italic ampersand from Mark Simonson's phenomenal [Bookmania](https://www.marksimonson.com/fonts/view/bookmania/). I used all of that to spin up a redesign that played with the colors of the photo shoot and the "sturdy elegance" and "swashy exuberance" of the typeface.

First up was the header, with a sign-painterly border following the letter shapes:

![Our names, in Bookmania bold italic, the ampersand right in the middle, and a light drop-shadow down and to the right.](./heading.png)

Thanks to modern CSS, this border is pretty easy to achieve:^[These are simplified as much as possible, but you can visit the site and poke around if you want _more_.]

```css
h1 {
  text-shadow: -1px 1px #faf4e6, -2px 2px #22744a;
}
```

I'm using two `text-shadow`s. The first matches the background color, and behind it is a slightly thicker shadow in the color I want to follow the line of the text.

I wanted to do something a bit extra for the borders on the images, rather than following the edge of a rectangle --- something that felt like it might be part of a scrapbook, maybe with the corners scooped out. Here's what I settled on:

![A photo of our dogs, with a description adjacent to them. The corners of the photo have been scooped out, and there's a border that matches the text in the heading.](./dogs.png)

If you're using a Chromium browser, the same effect was straightforward thanks to the new `corner-shape` property. ([Josh Comeau has a great write-up of this feature](https://www.joshwcomeau.com/css/bevel-corners/).) Here's what I needed:

```css
figure {
  border-radius: .5rem;
  box-shadow: -1px 1px #faf4e6, -2px 2px #22744a;
  corner-shape: scoop;
  overflow: hidden; /* this keeps the image from busting out from the container */
}
```

This won't work for other browser rendering engines, at least as of when I'm writing this. I could content myself with square corners, but in this case I really wanted to carry over the visual to as many viewers as possible, even though it's decorative. Chromium supports the workaround, so I'm wrapping the rules in `@supports` checks:

```css
@supports (corner-shape: scoop) {
  figure {
    border-radius: .5rem;
    box-shadow: -1px 1px #faf4e6, -2px 2px #22744a;
    corner-shape: scoop;
    overflow: hidden;
  }
}

@supports not (corner-shape: scoop) {
  figure {
    filter: drop-shadow(-1px 1px ##faf4e6) drop-shadow(-1px 1px #22744a);
  }
  
  picture {
    mask: radial-gradient(.5rem at .5rem .5rem, #0000 100%, #000) -.5rem -.5rem;
  }
}
```

One note about the fallback: `drop-shadow` filters stack relative to each other, instead of relative to the source container like you get with `box-shadow` or `text-shadow`. I'm eager for `corner-shape` to have wider adoption; it's a cleaner and (at least for me) a more intuitive approach to achieving this kind of effect. In the meantime I'm happy that I can give this to _all_ modern browsers.

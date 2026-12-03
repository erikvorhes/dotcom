---
title: Hung up on hanging punctuation
date: 2026-12-02
summary: 'An unpleasant surprise with subtle CSS-based typographic control.'
tags:
  - CSS
  - typography
  - punctuation
---

When I started putting this site design together, I decided to be a bit loose with the overall design. I figured I could refine as I go, rather than design for every eventuality or for the perfect layout.^[I doubt I'll ever get to the point where I'm totally satisfied with this design.]

I knew I'd need to handle `blockquote`s, so I went with the tried-and-true approach of placing a huge, decorative open double quotation mark before the text: 

```css
blockquote {
  position: relative;
  padding-inline-start: 2.5rem;
}

blockquote::before {
  content: "“" / "";
  opacity: 0.2;
  position: absolute;
  inset-block-start: -1.5rem;
  inset-inline-start: 0;
  font-size: 3lh;
  font-weight: bold;
}
```

With everything else going on in my hastily-assembled CSS, this results in a simple but clear way to distinguish longer quotes from regular text. Here it is, from [a post about some of the atrocities committed by the Trump administration](/notes/atrocities/):

<img src="desktop.png" class="pic-outline" alt="A screenshot showing the default blockquote layout. A large open double quote precede the text.">

Eventually I might want to do something fancier; I might even figure out a cleaner way to achieve the same design. At least for now I'm happy with the design. I was even willing live with some inconsistencies in rendering, like what I had in Safari:

<img src="safari-broken.png" class="pic-outline" alt="The same content as the previous screenshot, but the large open double quote has shifted to the left substantially.">

It's far from the worst problem I've encountered while working with CSS. I don't like the extra gap between the text and the opening quote, but it's survivable. But when I get to narrower screens, like my phone, it starts looking janky in a way that isn't at all satisfying!

<img src="mobile-broken.png" class="pic-outline" alt="The same content as the previous screenshot, but now the open double quote has spilled off the screen so it's a single, clipped open quote instead.">

And since on iPhones and iPads, at least, every browser app is really a skinned version of WebKit, there's no pretending it doesn't exist. Had I stumbled upon some weird rendering bug? I poked at a few things, but then I remembered that this isn't just any character rendered before the `blockquote`, it's a punctuation mark. I have a "base" rule in my CSS:

```css
p,
blockquote,
q,
figcaption,
li {
  hanging-punctuation: first allow-end last;
}
```

Oh, hey, could my layout be affected by that [`hanging-punctuation`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/hanging-punctuation) `first` rule? At some point I imagine I thought about this but may have assumed that somehow it wouldn't affect `blockquote::before`, even though it's treated as a child of `blockquote`. Or maybe I just didn't think about it at the time I added in the `blockquote::before` styles, since it rendered as expected in Chromium and Gecko browsers. Neglecting WebKit here was definitely on me, since `hanging-punctuation` is *only* supported in WebKit right now.^[LOL whoops]

*Why use hanging punctuation at all?* Using hanging punctuation helps a bit with vertical flow --- if a line starts with an open quote, the quote will float into the left gutter^[I assume you're writing in a left-to-right language, but the same principle should apply in other writing directions.] and allow the letters themselves remain vertically aligned. And at the end of a line, if punctuation is what would force a preceding word to wrap, now it won't.

Anyway, I updated my CSS to include this override:

```css
blockquote::before {
  hanging-punctuation: none;
}
```

And behold, things look fine!

<img src="mobile-fixed.png" class="pic-outline" alt="The same content as the previous screenshot, but with the original placement of the open double quote restored">

As `hanging-punctuation` is implemented elsewhere (or if you decide to work with it now) maybe you will run into similar problems and find your way here. In which case, I hope this is helpful!

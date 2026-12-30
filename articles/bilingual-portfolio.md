# Building a Bilingual Developer Portfolio
![A bilingual developer portfolio · Türkçe and English](./portfolio.png)

## A language switch should take you back to the same task

*By Staffi Aleria · Written with AI assistance based on the public Astro project.*

Imagine a player opens my Turkish Norsia.GG guide to find the phone pairing instructions. They choose English and land on the homepage. Technically the language changed. In practice they lost the page they came for.

The earlier sitemap listed an English homepage and seven pages in Turkish. Adding six English routes gave me seven pairs. The more interesting problem was keeping all the places that describe a page in agreement.

## Choose a route convention you can test

On [my portfolio](https://norsia.pages.dev/), Turkish lives at the root. English uses the same slugs under /en/. Both versions end with a slash. I can therefore derive the pair from either path.

~~~js
function translations(path) {
  const tr = path.startsWith('/en/') ? path.slice(3) : path;
  return { tr, en: '/en' + tr };
}
~~~

This example takes a normalized site pathname, including its trailing slash. Pass the pathname alone, without a query or fragment. The slash at position three is easy to miss. Slicing /en/projects/ at that position returns /projects/. The same operation turns /en/ into the root slash. It also leaves an unrelated path like /energy/ alone.

This convention has a limit. If I decide to publish a Turkish slug such as /projeler/ and keep /en/projects/, the names no longer match. I’d then use a stable page ID and a table of translated paths.

## Keep the identity, translate the page

Look at the [English developer profile](https://norsia.pages.dev/en/staffi-aleria/) and its [Turkish counterpart](https://norsia.pages.dev/staffi-aleria/). They have different titles and descriptions. They describe the same person.

The two ProfilePage records use different page identifiers. Their main entity points to a shared Person identifier. My GitHub name, Staffi13, is an alternate name. The Norsia organization identifies the same person as its founder.

That lets me change the biography without inventing a second identity. I apply the same idea to the Windows and Android companion. Its English and Turkish guides point to one software entity.

## Check the second host too

I keep a copy of the site on GitHub Pages. A reader switching languages there should stay on that host. A crawler reading the canonical link should find the preferred URL on norsia.pages.dev, in the language of the current page.

I use these checks for the English guide.

| Element | Expected destination |
| --- | --- |
| Turkish switch | /projects/norsia-gg/ |
| English alternate | https://norsia.pages.dev/en/projects/norsia-gg/ |
| Canonical on both hosts | https://norsia.pages.dev/en/projects/norsia-gg/ |
| Default language | https://norsia.pages.dev/projects/norsia-gg/ |

I check the reverse direction as well. A valid link can still send a reader to the wrong translation. Following the switch twice should recover the starting path.

The [route map and layout](https://github.com/Staffi13/Staffi13.github.io/tree/4dc423ecd37f8eb68e237f629619a8a57d900ca4/src) are public. The part I would reuse on the next site is the test that visits both sides of each pair. It catches a surprising number of mistakes that a single successful page load hides.

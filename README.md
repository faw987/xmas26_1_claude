# O Tannenbaum

A 3D Christmas tree in a single HTML file (three.js + TypeScript, transpiled in the browser). It slowly rotates, and its lights twinkle.

**Live:** https://faw987.github.io/xmas26_1_claude/

## Controls
- **Rotation**: from still to about 15 rpm
- **Ornateness**: from a minimalist tree with a few lights to an over-the-top one with tinsel, icicles, candy canes, bows and presents
- **Lights**: Warm, Multicolor or Cool
- Drag to orbit, scroll to zoom, press **H** to hide the controls

URL parameters set the starting values, for example `christmas-tree.html?orn=90&rot=10`.


## Presents (version 2)
Click a present under the tree to open it.

Add `present=` with a list of URLs, separated by commas, to put a specific gift in each present. Presents are matched to URLs in order and the list repeats when there are more presents than URLs. The pop-up shows the page's title, picture and description, plus a link to the page:

```
christmas-tree.html?orn=90&present=https://www.amazon.com/Some-Product/dp/B000000000,https://www.ebay.com/itm/Another-Item/123456789
```

Most shops (Amazon and eBay included) don't let other sites read their pages, so the browser can't fetch them directly. In that case the pop-up shows the product name taken from the URL and the link. To get the full page content, add `proxy=` with a CORS proxy prefix; the encoded gift URL is appended to it (for example `proxy=https://corsproxy.io/?url=`). Using a proxy sends the gift URLs to that service.

# Call from Afar · Which details survive a smaller screen?

I wanted an artist browsing open calls on a phone to answer a practical question quickly. Is there still time to apply? This Artenda-inspired directory makes the cost of simplifying a table unusually easy to see.

## One grant in two layouts

| [Desktop row](src/Table.js) | [Mobile row](src/TableMobile.js) |
|---|---|
| Oct 21 2022 · N/A · Craft Research Fund Project Grant · Grant · The USA | Craft Research Fund Project Grant |

The narrow row gives the title room but hides the deadline. Expanding it opens shared sample text about an Amsterdam residency, even for this grant. The first change I would make is to keep the title and deadline together and draw the expanded details from the same record.

[App.js](src/App.js) mounts both views. The [CSS breakpoints](src/index.css) overlap at exactly **725 px**, where both hide rules apply. That creates a specific boundary to inspect in the browser.

This snapshot supports browsing historical samples. Filtering, live data and eligibility checks belong to the original roadmap. The listings are unsuitable for application decisions.

<details>
<summary>Compare the layouts locally</summary>

```sh
npm ci && npm start
```

Find the same listing at 726, 725 and 724 CSS pixels. Compare the visible title, deadline and expanded description at each width. Inspect computed styles at 725 px to check the effect of the overlapping media queries.

</details>

[Product roadmap (archive)](https://github.com/thechenyuzhang/call-from-afar/blob/780a5418fb5cf685e8141750c09902d0e39fc64c/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)

# Call from Afar · Arts opportunity directory

This project explores how artists could browse grants and open calls on screens of different sizes. Dates, opportunity types and locations are stored with sample entries.

The directory was inspired by Artenda. Its design starts with a common decision for an artist looking through open calls, whether an opportunity is worth reading in detail before the deadline passes.

## Can an artist make the same decision on a phone?

Imagine a grant listing with a long title, a city and a deadline tomorrow. A desktop table makes several opportunities easy to scan at once. A narrow screen forces a decision about which details stay visible. Dropping the location might save space while making the opportunity impossible to assess.

Use a single listing as the unit of comparison.

| Detail | Desktop question | Mobile question |
|---|---|---|
| Title | Can two similar opportunities be distinguished? | Does the full title remain discoverable? |
| Deadline | Is the date associated with the correct row? | Is the date still adjacent to its title? |
| Location | Can the reader spot an eligibility constraint? | Does the location disappear on narrow screens? |

## Implementation

[App.js](src/App.js) renders [the desktop table](src/Table.js) and [the mobile table](src/TableMobile.js). Inspect one sample grant in both components to see which details survive the smaller layout.

Start the client, open the directory at desktop width and narrow the viewport. Check that dates and names still refer to the same row and that a long title remains readable.

## Run locally

```sh
npm ci && npm start
```

## Prototype scope

The repository contains a static directory prototype. Its sample deadlines are historical. The original database and filtering plans should be treated as design work.

## A practical next step

Capture the same long listing in both layouts and annotate which information is preserved. Before connecting a live directory, define a shared record shape for the two views. That would make it easier to detect stale or mismatched entries.

[Product roadmap (archive)](https://github.com/thechenyuzhang/call-from-afar/blob/780a5418fb5cf685e8141750c09902d0e39fc64c/README.md)

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)

# Call from Afar • Arts opportunity directory

This project explores how artists could browse grants and open calls on screens of different sizes. Dates, opportunity types and locations are stored with sample entries.

## How it works

[App.js](src/App.js) renders [the desktop table](src/Table.js) and [the mobile table](src/TableMobile.js). Inspect one sample grant in both components to see which details survive the smaller layout.

Start the client, open the directory at desktop width and narrow the viewport. Check that dates and names still refer to the same row and that a long title remains readable.

## Local setup

```sh
npm ci && npm start
```

## What you can inspect

The repository contains a static directory prototype. Its sample deadlines are historical. The original database and filtering plans should be treated as design work.

Local verification covered syntax in 7 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.

[Product roadmap at the original revision](https://github.com/thechenyuzhang/call-from-afar/blob/780a5418fb5cf685e8141750c09902d0e39fc64c/README.md)

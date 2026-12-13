# BizTrack

BizTrack is a browser app for managing products, orders and expenses. Our course team extended [Sumayyah’s original application](https://github.com/sumusa/biztrack) with order tracking by product ID, keyboard navigation and regression tests.

## Follow an order through the dashboard

An order for two \$12 caps with \$3 shipping and \$1 tax adds **\$28 to revenue** and **\$24 to the Hats category**. Revenue includes shipping and tax. The category chart counts the merchandise alone.

1. In **Products**, add a product with a unique ID and choose its category.
2. In **Orders**, select the product and enter the quantity, shipping and tax.
3. Return to **Dashboard** to see the order total and category sales. Try deleting the product while the order exists. The app keeps the link intact by blocking the deletion.

[orders.js](orders.js) records the unit price and product ID. [products.js](products.js) calculates units sold from linked orders. [script.js](script.js) groups line items by category and can match older orders by product name.

## Contributions by [Yongrun Huang](https://github.com/OrigamiW)

| Area | Changes | Merged work |
| --- | --- | --- |
| Input handling | Built table cells with DOM methods and assigned user input through `textContent`. | [#1](https://github.com/OrigamiW/biztrack/pull/1) |
| Accessibility | Added keyboard sorting, skip links and focus management for the sidebar. | [#2](https://github.com/OrigamiW/biztrack/pull/2) |
| Data integrity | Linked orders to products, calculated sales from orders and protected referenced products from deletion. | [#8](https://github.com/OrigamiW/biztrack/pull/8) |
| Regression tests | Covered orders saved without product IDs and categories with zero sales. | [#9](https://github.com/OrigamiW/biztrack/pull/9) |

## Run locally

From the repository root, start a static server with Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost on port 8000](http://127.0.0.1:8000/). The app stores records in the browser’s `localStorage` for this address. Charts and translations load ApexCharts and i18next from CDNs.

## Test

Use Node.js 24 and npm to run Vitest with jsdom.

```sh
npm ci
npm test -- --run
npm run test:coverage
```

The [run recorded in PR #9](https://github.com/OrigamiW/biztrack/pull/9) passed **134 tests across 7 files**. The [Vitest configuration](vitest.config.js) sets a minimum of 80% for each coverage measure. Open `coverage/index.html` to inspect a local run.

| Statements | Branches | Functions | Lines |
| ---: | ---: | ---: | ---: |
| 96.25% | 83.37% | 91.09% | 96.75% |

## Credits

[Sumayyah](https://github.com/sumusa) created BizTrack with guidance from [Sam](https://github.com/samwise-nl) and [Get Coding NL](https://www.getcoding.ca/coaching-program-nl). [About the original project](about.html).

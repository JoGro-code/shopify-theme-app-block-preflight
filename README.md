# Shopify Theme App Block Preflight

Check required Shopify app blocks in continuous integration before you deploy an Online Store 2.0 theme. This GitHub Action reads the JSON or JSONC product templates in your checkout. It works with any Shopify app block and needs no Shopify credentials or API access.

For each required placement, the check looks for the exact app block, checks that its section and parent blocks are enabled, and verifies that each appears once in the relevant display order. It also supports nested dynamic blocks and optional exact settings checks.

## Run on pull requests

Copy each full `shopify://apps/…/blocks/…/…` type from a known-good theme export. Use paths relative to the checked-out theme root. Set one placement per required template and block combination.

The example references `v1.0.0`. Use it once that release is published, or pin to the verified release commit SHA.

```yaml
name: Check Shopify app blocks
"on":
  pull_request:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  theme-preflight:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          persist-credentials: false
      - uses: JoGro-code/shopify-theme-app-block-preflight@v1.0.0
        with:
          placements: |
            [
              {
                "template": "templates/product.json",
                "blockType": "shopify://apps/example-app/blocks/replacement/12345678-1234-1234-1234-123456789abc"
              },
              {
                "template": "templates/product.alternate.json",
                "blockType": "shopify://apps/example-app/blocks/replacement/12345678-1234-1234-1234-123456789abc"
              }
            ]
```

| Input | Description |
| --- | --- |
| `placements` | Required JSON array. Each entry has a product template path and exact app block type. Set `settings` on an entry to compare its entire settings object. |
| `theme-root` | Theme directory relative to the checkout. Defaults to `.`. |

If a template uses a static Liquid block, review its placement in a Shopify Theme Editor preview. A passing check verifies the saved placement and ordering of dynamic blocks. Preview the rendered theme before publishing it. [Shopify app blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks/app-blocks) · [Static Liquid blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks/theme-blocks/static-blocks)

## Example with RVI Free

RVI Free lets a merchant show one approved size replacement in one buyer country. If the two products use different templates, add a placement for the RVI block on each template where you expect the offer. If they share a template, one placement is enough. In the public demo, EU 42 offers a verified alternative and EU 43 shows the case without one. [Open RVI in the Shopify App Store and choose View demo store](https://apps.shopify.com/recently-viewed-products-7?utm_source=github&utm_medium=referral&utm_campaign=rvi_first_merchant_202611&utm_content=theme_app_block_preflight)

## Run the tests

Use Node.js 24. The action uses Node.js built-ins and needs no dependency installation.

```sh
node --test check.test.mjs
```

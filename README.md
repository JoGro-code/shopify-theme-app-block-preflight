# Shopify Theme App Block Preflight

Check required Shopify app blocks in continuous integration before you deploy an Online Store 2.0 theme. This GitHub Action reads the JSON or JSONC product templates in your checkout. It works with any Shopify app block and needs no Shopify credentials or API access.

For each required placement, the check looks for the exact app block, checks that its section and parent blocks are enabled, and verifies that each appears once in the relevant display order. It also supports nested dynamic blocks and optional exact settings checks.

## Keep required app blocks when switching to Shopify Horizon

1. In Shopify admin, open **Online Store → Themes**. Select **Edit theme** on the unpublished Horizon theme. Open each product template you use, add the required app block through **Add block → Apps**, and save the draft.
2. Sync the saved Horizon draft files to your theme repository and check them out. In the workflow below, specify the exact block type and each required product template. A missing block, a disabled section or parent block, or incorrect display ordering makes the check fail.
3. Open a product using each template in the Horizon draft preview. Confirm that the block works before publishing. The check verifies the saved template files. [Shopify theme previews](https://help.shopify.com/en/manual/online-store/themes/adding-themes#theme-preview) · [Shopify app-block settings](https://help.shopify.com/en/manual/online-store/themes/customizing-themes/apps#add-an-app-block-to-a-section)

## Run on pull requests

Copy each full `shopify://apps/…/blocks/…/…` type from a known-good theme export. Use paths relative to the checked-out theme root. Set one placement per required template and block combination.

The example uses the published [v1.0.0 release](https://github.com/JoGro-code/shopify-theme-app-block-preflight/releases/tag/v1.0.0). To pin the exact commit, use `24954a08ad1858fb53044c5397f1feeb3b5f0163` in place of the tag.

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

Before publishing a Horizon draft, open both exact variants in the same preview and buyer country. Confirm that the offer opens the exact approved replacement. If you also have a sold-out size without an approved replacement, confirm that it shows no offer. [Try the RVI Free fit check](https://recently-viewed-products.fly.dev/shopify-footwear-fit-check?locale=en#footwear-pair)

## Run the tests

Use Node.js 24. The action uses Node.js built-ins and needs no dependency installation.

```sh
node --test check.test.mjs
```

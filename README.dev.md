# Radiance theme development flow

This repo is a customized Shopify Horizon theme. Keep custom work isolated in `rad_` files/templates whenever possible so Horizon updates can be pulled with fewer conflicts.

## Current remote setup

- `origin`: Radiance theme repo
- `upstream`: Shopify Horizon repo
- main working branch used here: `production`

Check anytime:

```bash
git remote -v
git branch --show-current
git status --short
```

## Local preview without publishing

Use Shopify's development theme preview:

```bash
./dev.sh
```

This uploads your current local files to a hidden development theme and prints preview/theme-editor links. Keep the terminal running while testing.

`dev.sh` is a shorthand for `shopify theme dev` and forwards any extra Shopify CLI arguments, for example:

```bash
./dev.sh --store your-store.myshopify.com
```

Preview the custom Comfort Colors shirt template without assigning it live:

```text
http://127.0.0.1:9292/products/YOUR-PRODUCT-HANDLE?view=rad_ccshirt
```

Example:

```text
http://127.0.0.1:9292/products/out-of-breath-t-shirt?view=rad_ccshirt
```

Why this works:

- The file `templates/product.rad_ccshirt.json` creates the alternate product template.
- The suffix is `rad_ccshirt`.
- The `?view=rad_ccshirt` URL parameter renders that template for preview only.
- You do not need to assign the template in Shopify Admin just to preview it.
- You do not need to commit or publish before using `shopify theme dev`.

## Validate before commit

Run:

```bash
shopify theme check
```

Known existing Horizon warnings may appear, for example the header setting count and divider doc params. Treat new errors/warnings in `rad_` files as things to fix before commit.

Also compare the custom product template against the default product template:

```bash
diff -u templates/product.json templates/product.rad_ccshirt.json
```

The expected difference should mainly be:

- the `rad_ccshirt_breadcrumbs` block
- the `rad_ccshirt_meta` block
- the `rad_ccshirt_after_cart` block
- any other intentional `rad_` customization

## Commit custom work

After preview and theme check pass:

```bash
git status --short
git add AGENTS.md
git add README.dev.md
git add blocks/rad_ccshirt_breadcrumbs.liquid
git add blocks/rad_ccshirt_title_style.liquid
git add blocks/rad_ccshirt_meta.liquid
git add blocks/rad_ccshirt_after_cart.liquid
git add blocks/rad_ccshirt_add_to_cart_icon.liquid
git add blocks/rad_ccshirt_swatch_cursor.liquid
git add blocks/rad_ccshirt_option_labels.liquid
git add snippets/rad_breadcrumbs.liquid
git add templates/product.rad_ccshirt.json
git add templates/product.rad_shirt.json
git commit -m "Add rad ccshirt product template"
```

Note: `templates/product.rad_shirt.json` is added above because it was renamed/replaced by `templates/product.rad_ccshirt.json`; Git needs to record the deletion.

## Safe Horizon update flow

Before pulling updates, make sure your work is committed or intentionally stashed:

```bash
git status --short
```

Fetch both your repo and Shopify Horizon:

```bash
git fetch --all --prune
```

Bring in updates already pushed to your Radiance repo:

```bash
git switch production
git pull --ff-only origin production
```

Check whether the latest fetched Horizon commit is already included:

```bash
git merge-base --is-ancestor upstream/main production && echo "Horizon is included" || echo "Horizon has newer commits"
```

If Horizon is already included, no direct upstream merge is needed.

If Horizon has newer commits, merge it in a separate update branch first:

```bash
git switch -c codex/horizon-update-YYYYMMDD
git merge upstream/main
```

Then resolve any conflicts, validate, and preview:

```bash
shopify theme check
shopify theme dev
```

Use the local preview URLs to test:

```text
http://127.0.0.1:9292/products/YOUR-PRODUCT-HANDLE
http://127.0.0.1:9292/products/YOUR-PRODUCT-HANDLE?view=rad_ccshirt
```

Only merge the update branch back into `production` after preview looks correct.

## Update-safe customization rule

Prefer this pattern:

- add new custom blocks in `blocks/rad_*.liquid`
- add new custom sections in `sections/rad_*.liquid`
- add custom snippets in `snippets/rad_*.liquid`
- add custom templates like `templates/product.rad_ccshirt.json`

Avoid editing shared Horizon files unless there is no practical alternative:

- `sections/product-information.liquid`
- `snippets/product-information-content.liquid`
- `templates/product.json`
- core header/cart/theme files

If a shared Horizon file must be edited, keep the diff tiny and clearly comment the reason so future Horizon merges are easier to review.

## Cart drawer customizations

The drawer includes two Radiance-only snippets:

- `snippets/rad_cart_drawer_enhancements.liquid` styles the drawer, including product images, labeled option values and checkout area, without affecting the cart page. `snippets/rad_cart_drawer_totals.liquid` presents the current total and applicable savings; `snippets/rad_cart_drawer_footer.liquid` adds its cart-page link.
- `snippets/rad_free_shipping_progress.liquid` shows progress toward the `rad_free_shipping_threshold` setting under Theme settings → Cart.

They are connected by small render calls in `snippets/cart-drawer.liquid`, which also selects the existing “Your cart” translation for its heading; option labels use a small drawer-only branch in `snippets/cart-products.liquid`. Keep those integration points when resolving future Horizon cart updates.

The same Cart threshold controls the `rad_announcement` shipping slide and the shipping badge and accordion in `rad_ccshirt_after_cart`. The custom `rad_header_announcements` section keeps Horizon's announcement layout while allowing the shipping slide to disappear at a zero threshold. Other RAD announcement slides retain editable text and styling.

## Header cart alert

`sections/rad_cart_alert.liquid` is a Header group section. It recolors the existing Horizon cart-count bubble and runs an expanding alert ring while the cart contains items. It uses Horizon's existing cart-bubble visibility state; it does not alter Horizon header or cart JavaScript.

Adjust its enable switch and badge colors in the theme editor under **Header → RAD cart alert**. Keep the `rad_cart_alert` entry in `sections/header-group.json` when resolving header group setting changes.

## Email signup popup

`sections/rad_email_popup.liquid` is included in the footer group and is disabled by default. Configure **Footer → RAD email popup** in the theme editor; selecting the section previews it even while disabled. The section supports centered and full-screen layouts, a delay, device/page targeting, and a dismissal cooldown. It uses Shopify's customer signup form with the `newsletter` tag and an optional configurable tag; configure welcome emails separately and test the store's double opt-in behavior. Successful submissions suppress the popup in the same browser, while dismissals use the configured cooldown; local browser storage does not identify subscribers across devices. Keep the `rad_email_popup` entry in `sections/footer-group.json` during Horizon updates.

## Contact page

`templates/page.rad_contact.json` uses `sections/rad_contact.liquid` for the reference-inspired contact layout while leaving the default contact template intact. The section renders the assigned page's title and content and submits through Shopify's contact form. Preview with `http://127.0.0.1:9292/pages/contact-us?view=rad_contact`; assign the template after review.

## Reusable collection grid

`templates/collection.rad_collection_grid.json` provides an alternate collection layout with square rounded product images, RAD “From” prices, horizontal filters and 24-item pagination. `sections/rad_collection_grid_style.liquid` scopes the heading, card and Sale-badge styling to this template. The standard `collection.json` remains separate. Preview a collection with `http://127.0.0.1:9292/collections/YOUR-COLLECTION-HANDLE?view=rad_collection_grid`, then assign the template to chosen collections in Shopify Admin after review. Sorting and the collection description remain controlled by the collection's Shopify settings.

## Homepage featured collection

The Product list section also provides a reusable **Featured Collection Grid** preset. Choose the collection and product count in the section, edit its header text and View all block, and optionally enable **Exclude current product** on product pages. The button defaults to the selected collection URL and supports an override. The preset's RAD style block hides Sale badges while retaining Sold out badges; existing style blocks default to showing them. The preset uses the RAD featured card price block, which renders `rad_featured_card_price`. The shared `_product-card` block allows theme blocks to make this reusable price block available; retain that small integration point during Horizon updates.

The homepage featured collection includes `blocks/rad_featured_collection_style.liquid` to scope its heading and product-card typography. Its grid spacing, square image ratio, and rounded corners are configured in `templates/index.json`; other product lists retain their own settings.

Its product-card custom Liquid block renders `snippets/rad_featured_card_price.liquid`, displaying the lowest variant price with a localized “From” label and no compare-at price. Theme Check may report this snippet as orphaned because the render call is stored in the template's custom Liquid setting.

## CC-shirt add-to-cart icon

`blocks/rad_ccshirt_add_to_cart_icon.liquid` hides the cart icon only when it is included in `templates/product.rad_ccshirt.json`. It keeps the shared Horizon add-to-cart block unchanged, so upstream updates do not conflict with this CC-shirt-specific choice.

## CC-shirt swatch cursor

`blocks/rad_ccshirt_swatch_cursor.liquid` gives available color swatches a pointer cursor and unavailable choices a not-allowed cursor, only on the CC-shirt template.

## CC-shirt product title

`blocks/rad_ccshirt_title_style.liquid` applies the product-title font, size, tracking, forest-green DM Sans heading style, price styling, related-products H2 styling, and spacing used by the CC-shirt design reference; it leaves a 12px mobile break between the gallery and product details. The related-products H2 loads the local `assets/rad-barlow-condensed-800.ttf` font because the reference uses Barlow Condensed 800; the rest of the storefront stays on the configured theme fonts. `blocks/rad_ccshirt_meta.liquid` supplies the matching star-rating row; its optional fabric, cotton, and fit labels are disabled in the CC-shirt template. `blocks/rad_ccshirt_swatch_cursor.liquid` provides color-label styling. `blocks/rad_ccshirt_option_labels.liquid` formats Color and Size as `Color: VALUE` and can add a linked “Find my size” control. `blocks/rad_ccshirt_mobile_media.liquid` starts the mobile gallery directly below the header, gives it a 32px gutter, and disables its swipe carousel; Color swatches choose the main image. `blocks/rad_ccshirt_gallery_pagination.liquid` removes the desktop thumbnail gallery and the mobile gallery pagination, which Horizon does not expose as a no-pagination setting. `blocks/rad_ccshirt_after_cart.liquid` provides the three product accordions with matching shirt, hanger, and delivery-truck icons plus the compact chevron indicator. `blocks/rad_ccshirt_media_zoom.liquid` keeps Horizon’s image-click viewer constrained with a large close button and no thumbnail rail; it holds the complete mockup at 1× on mobile rather than enabling pinch or double-tap zoom. `blocks/rad_ccshirt_variant_media_sync.liquid` selects the matching Color from an explicit gallery-thumbnail click on larger screens. `blocks/rad_ccshirt_media_breadcrumbs.liquid` renders the desktop breadcrumb above the media frame while keeping the original details breadcrumb hidden in place, preserving the existing title and image spacing. These are included only in `templates/product.rad_ccshirt.json`, leaving shared Horizon title, price, review, variant-picker, and media-gallery styles unchanged.

## Mobile menu icon

`sections/rad_header_mobile_menu_icon.liquid` is included in the header group to replace Horizon’s two-line mobile menu glyph with a compact three-line, forest-green icon, without changing Horizon’s shared header or icon assets.

## Desktop menu typography

`sections/rad_header_menu_typography.liquid` is included in the header group to style the desktop primary menu as 16px DM Sans semibold title case and show the existing submenu arrows. It also gives a `/collections/sale` menu link the reference red. Keep this section separate from Horizon’s `_header-menu` block when updating the theme.

## Policy page styling

Shopify renders policy pages outside the regular JSON template system. The existing RAD header typography section loads `snippets/rad_policy_style.liquid` for paths under `/policies/`, while policy content remains managed in Shopify. The snippet uses `asset_url` for the bundled Help Center heading font, keeping it portable between themes and stores. Preview policy pages in the development theme before publishing; retain the small render call in the RAD header section during updates.

## Reusable information page

`templates/page.rad_page.json` uses `sections/rad_page.liquid` and the same `rad_policy_style` snippet as the policy pages. It displays the assigned Shopify page's title and rich-text content. Preview with `/pages/YOUR-PAGE-HANDLE?view=rad_page`, then assign **rad_page** to a page in Shopify Admin after review. The default page template remains unchanged.

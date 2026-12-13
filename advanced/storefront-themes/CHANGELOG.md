# Theme contract changelog

> **Latest version.** This copy shipped with your theme download and may be outdated.
> The authoritative, always-current changelog is online:
> https://b2bware.documentationai.com/changelog

This file tracks changes to the **theme authoring contract** (directives, form types, `$store`
keys, canonical surface, tokens). It is not the platform-wide release log. Dates are UTC.

## 2026-12-11 — Published content on any page

- `@storefrontContentEntries('type-slug', 'var')` … `@endstorefrontContentEntries` assigns `{ type, entries }` for published rows the visitor may see. A missing type skips the block.
- `@storefrontContentEntry('type-slug', selector, 'var')` … `@endstorefrontContentEntry` assigns `{ type, entry }`. The selector is a slug, `['id' => '…']`, `['query' => 'entry']`, or `['route' => 'entrySlug']`.
- `pages/news.blade.php` is served at `/news` and at `/news/{entrySlug}` when `news` is not a content type. `@storefrontWhenRoute('entrySlug')` … `@else` … `@endstorefrontWhenRoute` splits the list and the detail.
- The path segment must be slugable: `[A-Za-z0-9][A-Za-z0-9\-_]*`. A slug, a slug-shaped id, and a UUID fit. A title with spaces does not. Lookup tries the slug first, then the id.
- A detail URL whose entry is missing, a draft, scheduled in the future, trashed, or outside the visitor's audience is a platform 404. A published entry with an empty customer-group list stays on the theme page and the entry block is left out. See `fetch-and-auth.md` §9.12.1 and `page-recipes.md` §10.7.

## 2026-11-09 — Content listing category filters

- `contentListing.category_filters` exposes `{ slug, label, field_code, parent }` from category-picker taxonomies shown on the storefront. A picker with `show_on_storefront` off is omitted. The default `partials/content-category-filters.blade.php` renders category links, marks the active link with `aria-current="page"`, and preserves locale and card view; no picker or an empty taxonomy renders no filter bar. See `view-data.md` § Content types.

## 2026-10-30 — Nested content fields for custom themes

- **Canonical surface.** `pages/__content-listing.blade.php` and `pages/__content-detail.blade.php` are fixed pages. Canonical partials: `partials/content-field-value.blade.php` (any depth) and `partials/content-listing-cell.blade.php`. Do not use `@php` or `request(` on these files. See `hard-rules.md`.
- **Presented field** now includes `show_on_storefront` plus picker extras: `code`, `label`, `picker_id`, `value`, `empty`, `display`, `html` (rich text, detail), `excerpt` (rich text, 140 characters), `href` (text-link), `hex` (color), `media` (`{ url, name, is_image }`), `items` (options / tags / category names), nested `fields` (complex, recursive) and `rows` (`[{ fields: […] }]`, collection, recursive).
- **Default theme** listing columns and the detail loop only fields with `show_on_storefront`. New complex / collection fields default to hidden.
- **Custom themes** still receive every shop-safe field except password and JSON on `entry.fields` and `entry.fields_by_code.{code}`. Look a hidden tree up with `data_get($entry, 'fields_by_code.specs')` or `data_get($contentEntry, 'entry.fields_by_code.specs')`. Include `partials/content-field-value` at any depth (`compact` on the listing).
- **Password and JSON** values are omitted from shop view data. Media `url` is the public file — wrap images in `@storefrontImage` and set width and height. Use these keys only; not raw item documents. See `view-data.md` § Content types.

## 2026-10-29 — Content listing grid and cards

- **`contentListing.listing_view`** is `grid` or `cards` from `?view=`. `contentListing.category` echoes the optional category filter on the listing URL.
- **Default theme:** `__content-listing` is a horizontally scrollable data grid on desktop and a card list on phones. Desktop has a grid/cards toggle (catalog toolbar pattern). Link and email fields are native `<a>` buttons (right-click copies the URL). Media opens in a new tab; images use `@storefrontImage` at 80×80 with width and height. Compact rich text is truncated at 140 characters. See `view-data.md`.

## 2026-10-29 — Content types in the shop header

- **`$storefrontContentNav`** — content types marked “show in storefront navigation” appear next to Categories. Each item is `{ label, path, href }`. Empty when none are marked. Default theme: `partials/content-nav-links.blade.php` from `partials/nav.blade.php`.
- **Listing / detail view data.** A matching routable type injects `contentListing` (`type`, `columns`, `entries`, `listing_view`, `category`) or `contentEntry` (`type`, `entry` with `slug`, `fields`, `fields_by_code`). `__content-listing` is a read-only field table; `__content-detail` is label and value. Each picker has a dedicated shop render. Include `partials/content-field-value`. See `view-data.md`.

## 2026-10-27 — Quieter impersonation banner

- **Default theme:** the impersonation bar uses the page surface, body text, and outline actions. It no longer uses the warning fill. See `partials/impersonation-banner.blade.php`.
- **Default theme:** customer selection keeps the search field and **Continue as selected user** in place. Results scroll inside a fixed-height pane, so a new search does not move the form.

## 2026-10-26 — Sales agent company search

- **Customer selection** opens on company search. `$searchMode` is `company` or `user`. `$companies` is the company-step paginator (empty on the user step and the drill-in). `$selectedCompany` is set while drilling into one company. `$customers` is the user list for user mode and the drill-in. On the company step it is still the flat people list for `q`, so an override that only loops `$customers` keeps showing people.
- **Company row:** `id`, `name`, `company_number`, `email`, `user_count`, and `user` (one eligible user, or null). One user submits that `customer_id`. Several users link to `?company={id}`.
- **Form** is unchanged: `customer-selection` posts `customer_id` and optional `redirect`. A copied `pages/customer-selection.blade.php` does not pick up the company layout until that file is updated. See `page-recipes.md` §10.4.

## 2026-10-25 — Store fallback payment method

- **`$store['default_billing_method_id']`** and **`$store['hide_payment_method']`** come from Settings → Configuration → Storefront. The id is the store fallback, not the method selected for this shopper. Hide is false when no fallback is saved.
- **Checkout `$defaultBillingMethodId`** is the shopper's own default when that method is visible, else the store fallback when it is visible, else empty. Hide removes the Payment method block only when a method resolved. See `view-data.md` and `page-recipes.md` §10.2.

## 2026-10-25 — Built-in catalog sort orders

- **`$sort`** accepts `price_asc` and `price_desc` on All Products and category listings, plus newest, oldest, and name. Price order uses the product's regular price. See `catalog.md`.

## 2026-10-25 — Catalog sort no longer has a relevance option

- **Default theme:** All Products, category listings, and catalog export no longer list a relevance sort. Remove that `<option>` from a theme that copied it.
- **`$sort`** is the store's default sorting attribute, or `newest` when none is configured, whenever the URL omits `sort` or sends a key the catalog does not accept. An accepted `sort` is echoed as-is. Search uses the same key. See `catalog.md`.

## 2026-10-23 — Product photos stay whole; grid cards share a height

- **Default theme:** product photos on the grid card, the list thumbnail, gallery thumbnails, the cart, orders, and proposals use `object-contain`. Grid cells are `h-full` so the square image, two-line title, and bottom price block line up. Logos, flags, and sign-in backgrounds are unchanged.
- **Hard rule:** do not crop a product photo with `object-cover` or with `@storefrontImage`'s `aspect_ratio` argument. Width and height together fit inside the box. Bunny Optimizer must be enabled on the pull zone or the original file is served. The URL helper is unchanged. See `seo-and-images.md` §9.11 and `hard-rules.md` §9.

## 2026-10-08 — `@storefrontImage` hard rule + desk media + Bunny API notes

- **Hard rule** (also in `hard-rules.md` §9): every catalog / customer `media_url` in an
  `<img src>` **must** use `@storefrontImage(...)`. Raw Bunny or SpiderDesk media URLs fail
  review.
- **Platform:** `@storefrontImage` now appends sizing params for the SpiderDesk / user-service
  host (`USER_SERVICE_BASE_URL`) as well as Bunny `*.b-cdn.net` / configured pull zones — so
  desk `/media/...` tiles resize for every tenant, not only Bunny-hosted media.
- **Docs:** `seo-and-images.md` §9.11 documents the platform subset (`width`, `height`,
  `quality`, `aspect_ratio`) and the broader Bunny Dynamic Images API (crop, format, filters,
  …) for author reference.

## 2026-10-01 — Category UI type in the header

- **`$store['category_ui_type']`** (`list` default | `mega_menu`) and **`$store['mega_menu_depth_start']`** (`0` default) drive the header category nav. `list` links to the categories index. `mega_menu` opens `$megaMenuCategories` (that depth and the next). See `view-data.md`.
- Default theme: `partials/nav.blade.php`. `$rootCategories` is unchanged (footer, catalog export).

## 2026-10-01 — CAPTCHA on storefront forms

- **New directive `@storefrontCaptcha`** — place the tenant's CAPTCHA widget at an exact spot
  inside a `@storefrontForm`. Entirely optional: a protected form that omits it gets the widget
  injected just before `</form>`, and using the directive suppresses that injection so the
  widget never renders twice. See `blade-api.md` and `forms.md`.
- **New `$store['captcha']`** — client-safe configuration (`enabled`, `provider`, `site_key`,
  `token_input`, `protected_forms`) for themes that want to render their own copy around the
  widget. The secret key stays server-side.
- **The provider script loads through `@storefrontScripts`.** A layout without it cannot submit
  a protected form.
- Tenants choose which of `login`, `register`, `forgot-password`, `reset-password`,
  `verify-email`, `resend-verification` and `cms-form` to protect; verification is server-side,
  and the failure message renders inside the widget wrapper. No theme change is required.

## 2026-09-22 — Default catalog sort

- **`$sort` on All Products and category listings** may be `<attribute_code>` or `-<attribute_code>` when the store has a default sorting attribute and the URL has no `sort`. Direction follows the store setting (ascending unless set to descending). An explicit `sort` query, including `relevance`, is unchanged. No new `$store` key.

## 2026-09-21 — Incoming stock on the product page

- **`$stockInfo.incoming`** (and `$variantRows[*].stock.incoming`): list of
  `{ quantity, date, undated }` when ProductHub **Show incoming on storefront** is on.
  Quantity on `$stockInfo` is **buyable**, not raw on-hand. Catalog `in_stock` filters
  `stock.buyable_qty > 0`. See `view-data.md` (`$stockInfo`) and `catalog.md`.
- Default theme: simple English `@t('Incoming')` list on `partials/product-details.blade.php`.
  Switch off → no incoming in theme data.

## 2026-09-04 — Address country is a select

- **New helpers:** `storefront_countries()` (canonical `['name','iso2','iso3']` list, sorted by
  name) and `storefront_country_name($value)` (resolve a name/ISO2/ISO3 value to its canonical
  name for preselecting an `<option>`) — see `blade-api.md` §9.
- **Address `country` is now a `<select>`** in the account address form, checkout (billing +
  shipping) and the registration company block, built from `storefront_countries()`. The server
  validates it with the `ValidCountry` rule (accepts name, ISO2 or ISO3); the stored value is the
  country **name**. Do not render `country` as a free-text input — see `forms.md` §9.5.

## 2026-08-31 — Pricing rendering contract

- **New doc:** `pricing.md` (§9.16) — the single source of truth for price resolution and the
  per-surface rendering matrix (catalog card / product detail / cart line). Matrix rows are
  asserted by platform tests.
- **`priceViews` / `priceView` behaviour:** `compare_excl` / `compare_incl` are now populated
  for **every** discount type (group, company-group, 1+ tier, catalog rule, ERP provider) —
  previously only date-windowed special prices produced a compare-at. Catalog listings also
  stack catalog price rules, so the displayed price always equals the cart charge.
- **Cart lines:** `original_price_*` / `has_discount` now baseline on the regular list price,
  so tier- and contract-priced lines report a discount.
- **Product page:** `$tierPrices` now excludes tiers equal to the displayed unit price (a 1+
  tier is the base price, not a volume discount). `$contractPrice` is unchanged in shape; the
  default theme renders it as a label-only badge inside the main price block instead of a
  separate box.
- **List view (default theme):** rows emit `data-line-original-unit` + `data-tier-prices`;
  the live total is tier-aware and shows a struck original total when discounted.

## 2026-08-24 — Graceful account deletion (grace period)

- **`profile-delete` behaviour change:** no longer deletes immediately — it now *requests* deletion
  (still takes `current_password`) and emails a 6-digit confirmation code.
- **New form types:** `profile-delete-confirm` (`token`, 6 digits) and `profile-delete-cancel`.
- **New profile page view data:** `$deletionRequest` (`null` or
  `{status: 'awaiting_confirmation'|'scheduled', scheduled_for, expires_at, grace_days, …}`).
  After confirmation the account is soft-deleted only once the grace period (default 14 days)
  elapses; the customer can cancel during that window.
- See `forms.md` and `page-recipes.md` §10.5.

## 2026-08-18 — Parent category branch display mode

- **New `$store` key:** `branch_display_mode` (`children` default | `products` | `both`) — store-wide default for how parent categories with children render.
- **Category page view data:** `$branchDisplayMode`, `$showChildren`, `$showProducts`. Themes must branch on these (not `$isLeaf` alone). When products show on a branch, the listing uses descendant-aware `anchor_category_id` filtering.
- **Per-category override:** ProductHub `Category.branch_display_mode` (`null` = inherit store default).
- See `catalog.md` and `view-data.md`.


---
title: SEO & images
description: @storefrontSeo structured data and @storefrontImage CDN optimisation.
---

## 9.10 SEO & structured data — `@storefrontSeo`

The platform owns the entire SEO `<head>`. A theme places **`@storefrontSeo` once inside its layout `<head>`** and gets, on every page, for free:

- `<meta name="description">` and `<meta name="robots">`
- `<link rel="canonical">` plus `<link rel="alternate" hreflang>` for every locale (and `x-default`)
- Open Graph (`og:*`) and Twitter Card (`twitter:*`) tags
- JSON-LD structured data: `Organization` + `WebSite` (with a `SearchAction`) on every page, a `BreadcrumbList` matching the on-page trail, and — where relevant — `Product`, `CollectionPage` and `ItemList` graphs.

```blade
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>@yield('title', $store['name'])</title>
    @storefrontSeo
    @yield('head')
    {{-- theme CSS … --}}
</head>
```

**Do not hand-roll SEO tags.** Don't add your own `<meta name="description">`, canonical, hreflang, Open Graph or JSON-LD — `@storefrontSeo` already emits them and a second copy confuses crawlers. The `<title>` stays yours (set it with `@section('title', …)`); everything else in the head is platform-owned. There is no `partials/seo-head.blade.php` — use `@storefrontSeo` instead.

SEO text follows the URL locale. A product's or category's `seo.meta_title` and `seo.meta_description` can be translated per store language (Translations Table, attribute codes `seo.meta_title` / `seo.meta_description`), and the platform paints the translation onto `$product->seo` / `$category->seo` before the head renders, so `data_get($product, 'seo.meta_title')` in a theme title already returns the German title on `/de-de/…`. A language without a translation keeps the base text. Builder pages and content entries follow the same rule: a page's SEO settings can be translated per language (Translations Table, the same attribute codes), a content entry's `seo_title` / `seo_description` per language in its `i18n`, and the meta description, Open Graph and canonical use the text for the URL locale. On a content entry page the `<title>` stays the theme's.

### What each page contributes automatically

| Page                                  | Title / description source                                            | Structured data                     |
| ------------------------------------- | --------------------------------------------------------------------- | ----------------------------------- |
| Product (`product.blade.php`)         | `seo.meta_title` / `seo.meta_description` (→ name / short description) | `Product` or `ProductGroup` with brand, GTIN, attributes (+ price-gated `Offer`) |
| Category (`category.blade.php`)       | `seo.meta_title` / `seo.meta_description` (→ name / description)       | `CollectionPage` + `ItemList`       |
| Products index (`products.blade.php`) | store defaults                                                        | `ItemList`                          |
| Content entry (`__content-detail.blade.php`) | `seo_title` / `seo_description` (→ first text field / first rich-text field) | `BlogPosting`                       |
| Everything else                       | store defaults                                                        | `Organization` + `WebSite` + `BreadcrumbList` |

Set a page `<title>` from the same SEO data so it matches the meta:

```blade
@section('title', data_get($product, 'seo.meta_title') ?: data_get($product, 'name') ?: t('Product'))
@section('title', data_get($contentEntry, 'entry.seo_title') ?: data_get($contentEntry, 'type.singular_label'))
```

The resolved title is also in the platform SEO data (`title` next to `meta`, `links`, `jsonLd`) for pages that bind it.

### Canonical URLs

A product's canonical, `og:url`, hreflang alternates and `Product.url` always name its slug (`/{locale}/products/{slug}`), whatever URL the visitor used. Query strings (`?variant=`, tracking parameters) never reach the canonical. A product without a slug keeps the URL it was opened on. Opening a product by id when it has a slug answers **301** to the slug URL, with or without a URL rewrite row; the query string is kept on the redirect.

The 404 page (`pages/not-found.blade.php`) gets `noindex, follow` and no canonical, `og:url`, hreflang alternates or BreadcrumbList, and its `$breadcrumbs` are *Home › Page not found*, so the requested path (for example another language's slug) never shows up as a label.

### Price visibility

Structured data respects the price-visibility gate (§9.6): when the store hides prices until login, **no** prices appear in any `Offer`, `product:price:*` or `og:availability` tag. You get this automatically — never echo a raw price into a `<meta>` or `<script>` yourself.

Which attributes fill brand, GTIN, MPN, colour, material, size, weight and country of origin is a store setting (admin **Store › SEO › Structured data**), not theme code. Do not add a second Product node for them.

### Indexing, robots.txt & sitemap.xml

The tenant's **"Allow search engines to index your pages"** setting (`seo.robots`, `index` or `noindex`) is exposed as `$store['indexable']` and drives `<meta name="robots">` automatically; transactional and account pages (cart, checkout, account, login, …) are always `noindex`. New stores start with `noindex` and the merchant opts in when the shop goes live; a store with no stored value is treated as indexable. The platform also serves a tenant `robots.txt` (blocks everything while the store is `noindex`, otherwise allows crawling, disallows the transactional paths and lists the sitemap) and `sitemap.xml` (an index of numbered `sitemap-1.xml`, `sitemap-2.xml`, … files with hreflang alternates for every store language, configured under **Store › SEO › Sitemap**) — a theme need do nothing for either, and must not ship its own `robots` meta tag.

---

## 9.11 Product images — `@storefrontImage`

**Hard rule.** Every catalog / customer media `src` (products, categories, gallery, cart, order history, custom `@fetch` tiles that show `media_url`) **must** go through `@storefrontImage(...)`. Never put a raw `media_url` in an `<img src>`. A full-resolution original on a category grid routinely costs megabytes per tile; the directive asks the image edge for a display-sized variant instead.

```blade
<img src="@storefrontImage($url, 400, 400, 85)" alt="{{ $product->name }}" loading="lazy">
```

Arguments: `@storefrontImage($url, $width?, $height?, $quality?, $aspectRatio?)`. Width, height and quality are optional integers; aspect ratio is an optional `"16:9"`-style string. Omitted (`null`) arguments are skipped.

### Which hosts get resized

The platform appends sizing query params only when the URL host is one of:

| Host | Why |
| --- | --- |
| `*.b-cdn.net` | Tenant Bunny pull zone on the media row |
| Configured global Bunny pull-zone host | Shared DataHub CDN |
| SpiderDesk / user-service host (`USER_SERVICE_BASE_URL`) | Desk `/media/...` URLs — same `width` / `height` / `quality` API |

Anything else (theme `@themeAsset`, store placeholder, unknown external host, empty string) is returned **unchanged** — so the directive is always safe to wrap. Existing query strings (signed tokens, etc.) are preserved.

On Bunny, sizing only takes effect when **Bunny Optimizer** is enabled on the pull zone. The params are the [Transform API](https://bunny.net/optimizer/transform-api/). When Optimizer is off the CDN ignores them and serves the original. Desk media always honours `width` / `height` / `quality`. The directive cannot turn Optimizer on.

### What `@storefrontImage` emits (platform subset)

The directive maps to Bunny Optimizer / desk query params:

| Argument | Query param | Effect |
| --- | --- | --- |
| `$width` | `width` | Resize to this width (px), keep aspect ratio |
| `$height` | `height` | Resize to this height (px), keep aspect ratio |
| `$quality` | `quality` | Compression `0`–`100` (typical storefront: `80`–`85`) |
| `$aspectRatio` | `aspect_ratio` | Crop to `W:H` (e.g. `1:1`, `16:9`) **before** resize |

When **both** `width` and `height` are set **without** `aspect_ratio`, Bunny keeps the aspect ratio and fits the image inside that box. Do **not** pass `aspect_ratio` for a product photo — that argument crops before resize. A category tile may pass width only (`null` height) for the same reason.

### Bunny Dynamic Images API — what else is possible

Bunny Optimizer's [Dynamic Images](https://bunny.net/docs/optimizer/dynamic-images/overview) API supports far more than the directive exposes. Themes should still go through `@storefrontImage` for everyday sizing; do **not** hand-append Bunny params to random hosts. Useful reference (Optimizer must be on):

| Area | Params (examples) | Notes |
| --- | --- | --- |
| Resize | `width`, `height` | No upscale by default; optional `upscaling=resampling` |
| Crop | `aspect_ratio=1:1`, `crop=800,600`, `crop_gravity=north`, `focus_crop`, `face_crop` | Crops run **before** resize |
| Quality / format | `quality=85`, `format=webp` / `avif` / `jpeg` / `png` | Prefer zone-level auto-WebP when available |
| Filters | `sharpen=true`, `blur=…` | Use sparingly on catalog |
| Color / light | `brightness`, `contrast`, `saturation`, `gamma`, `hue`, `tint`, `sepia` | Brand look-ups only |
| Geometry | `flip`, `flop`, `rotate` | 90° steps for rotate |

**Transformation order on Bunny:** crop → resize → flip/rotate → filters → color → format/quality.

`@storefrontImage` intentionally covers the storefront subset (`width`, `height`, `quality`, `aspect_ratio`). Advanced transforms are a platform/CDN concern — open a product request if a theme needs a first-class directive for `format`, `crop`, or Image Classes.

### Resolving product / category images

Resolve a product's main image with `resolved_main_media` — the single, ready-to-use image the platform resolves for every product. Cascade (same order as the ProductHub API `main_media` field):

1. primary image on **this** product (`is_primary` + `media_type=image`)
2. else this product's first own image by `sort_order`
3. else a child-variant primary (configurable parents with **no** own images)
4. else the configurable **parent** product's own primary / first image (variants with no own images)
5. else `null` — do **not** use a linked category image

When `resolved_main_media` is null, listing cards and the product gallery fall through to `$store['product_placeholder']` (tenant branding / theme product placeholder), then the theme's generic image placeholder.

The CDN / desk URL lives under `media_url`:

```blade
@storefrontImage(
    data_get($product, 'resolved_main_media.media_url')
        ?? data_get($product, 'main_media.media_url'),
    400, 400, 85
)
```

> Never read `mainMedia.media_url` directly — `mainMedia` is a has-many relation (a *collection* of primary images), so a dotted `mainMedia.media_url` resolves to `null`. Always use `resolved_main_media` (with `main_media` as the serialized fallback).

On the **product detail** page prefer the controller's `$galleryImages` payload (see *Configurable products*) for the gallery — primary/own-first, then `sort_order`, mode-aware for variants. Pass it to `components/product-gallery` and render the thumbnail rail whenever `count($images) > 1`. Listing cards keep using `resolved_main_media` so the card thumbnail matches the detail main image.

**Gallery rail layout (no custom CSS).** The rail must stay exactly as tall as the main image, however many thumbnails there are. A plain flex sibling can't: its own content height feeds the flex line, so a long rail stretches the row. `components/product-gallery` instead takes the rail out of flow on tablet+ — the figure gets `tablet:relative tablet:pl-24` (only when a rail is rendered) and the rail gets `tablet:absolute tablet:top-0 tablet:bottom-0 tablet:left-0 tablet:w-20`, so the figure's height comes from the main image's `aspect-square` box alone and the rail spans it edge to edge. Inside the rail, the two `h-8` arrows and the `flex-1 min-h-0 overflow-auto` scroll track share that height, so the arrows always sit inside the image's bounds. The arrows are styled as real buttons rather than bare glyphs (`rounded-lg border border-border-subtle bg-neutral-white text-neutral-800`, hover to primary — a border, never a shadow) and take `tablet:w-full` so each one spans the thumbnail column edge to edge; on the phone strip they stay 32px squares. The white fill and `neutral-800` glyph are deliberate literals-via-token so the pair keeps its contrast in dark mode, where the rail sits on a near-black page. The rail is a horizontal strip below the main image on phones (`flex-col-reverse` figure, default `flex-row` rail), where the same two arrow buttons sit **left and right** of the strip: each button ships both glyphs and shows the one matching the current axis (`tablet:hidden` chevron-left/right, `hidden tablet:block` chevron-up/down), and the inline module measures `scrollWidth`/`scrollLeft` below 768px and `scrollHeight`/`scrollTop` above it. Arrow **presence** follows overflow only: once revealed, both arrows stay in the layout and are merely `disabled` + `opacity-40` at the ends. Hiding one at an end (the pattern the header category row uses) would hand its 36px back to the track mid-gesture, and that resize reads as a snap while trackpad-scrolling — the native scroll has to stay fluid, only the arrow clicks animate (`behavior: 'smooth'`).

### Product photos stay whole

A product photo uses `object-contain` inside a fixed frame: `aspect-square` on a grid card and the gallery, a fixed width and height on a list row, cart line, order line, and proposal line. Do not use `object-cover` for product media. Logos, language flags, and sign-in backgrounds are not product photos and may still fill their box.

The frame is what keeps a wide photo and a tall photo the same size on the page. `object-contain` leaves empty space inside that frame instead of cutting the product off. `@storefrontImage` asks Bunny or desk for those display pixels. It does not crop unless you pass `aspect_ratio`.

### Equal-height grid cards

List rows are not equal-height cards. A grid card is:

- the `<li>` is `h-full` (on favorites, `flex h-full flex-col`, with anything under the card — such as Remove — left outside the card)
- the article is `flex h-full flex-1 flex-col`
- the image link is `aspect-square overflow-hidden`
- the title is `line-clamp-2 min-h-12`
- the price and the button sit in a block with `mt-auto`

`flex-1` only matters when the cell is a flex column. On a plain grid cell, `h-full` is what stretches the card so `mt-auto` can pin the price.

Recommended sizes per surface (quality 85). These are fit-inside sizes, not crops:

| Surface                         | Width × Height | Notes |
| ------------------------------- | -------------- | ----- |
| Catalog grid card               | 400 × 400      | `object-contain` in an `aspect-square` frame |
| Category tile                   | 320 × null     | Width-only. Category tiles already use `object-contain` |
| Catalog list-row thumbnail      | 200 × 200      | `object-contain`. The row is not stretched to a shared height |
| Product gallery — main image    | 800 × 800      | `object-contain` in an `aspect-square` frame |
| Product gallery — thumbnail     | 150 × 150      | `object-contain` |
| Cart / checkout line thumbnail  | 160 × 160      | `object-contain` |
| Order-history line thumbnail    | 80 × 80        | `object-contain` |

Only the real image `src` is wrapped. A tenant product placeholder stays unwrapped and still uses `object-contain` so it is not cropped:

```blade
@if(data_get($product, 'resolved_main_media.media_url') ?? data_get($product, 'main_media.media_url'))
    <img src="@storefrontImage(data_get($product, 'resolved_main_media.media_url') ?? data_get($product, 'main_media.media_url'), 400, 400, 85)" alt="{{ $product->name }}" class="w-full h-full object-contain" loading="lazy">
@elseif(!empty($store['product_placeholder']))
    <img src="{{ $store['product_placeholder'] }}" alt="{{ $product->name }}" class="w-full h-full object-contain" loading="lazy">
@else
    <img src="@themeAsset('img/placeholder.svg')" alt="{{ $product->name }}" class="w-full h-full object-contain p-6 opacity-40" loading="lazy">
@endif
```

---

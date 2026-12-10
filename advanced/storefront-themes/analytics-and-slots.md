---
title: Analytics & slots
description: Consent-gated analytics and @storefrontSlot module/CMS content slots.
---

## 9.13 Analytics, cookie consent & custom scripts

The platform ships a **complete, consent-gated analytics layer** — Google Tag Manager, Google Analytics 4 and Microsoft Clarity — that a store owner turns on in the B2BWare admin (**Store setup → Integrations**). A theme opts in with **two drop-once directives**; everything else (which tag loads, the cookie-consent modal, the e-commerce events) is handled by the platform. There is **nothing tenant-specific to hard-code** in a theme, and nothing loads for a store that has not configured tracking.

### The directive

Add `@storefrontAnalytics` once, as high as possible inside `<head>`, to every layout (`layouts/shop.blade.php`, `layouts/auth.blade.php` and any custom layout). It emits the `window.dataLayer` init, a small config object, and the **on-demand** analytics runtime (loaded only when tracking is configured):

```blade
<head>
    @storefrontColorScheme
    @storefrontAnalytics   {{-- keep this as high as possible in <head> --}}
    ...
</head>
```

It is a **safe no-op** when the store has configured no tracking — it emits nothing, loads no script and sets no cookie — so include it always.

### How it works (you wire none of this)

- **Nothing loads before consent.** On the first visit the runtime shows a first-party cookie-consent modal (Accept / Reject). No Google or Clarity tag — and no request to them — happens until the visitor **accepts**. A rejection is remembered and nothing loads. The decision is stored in `localStorage`, scoped to the store.
- **One method — the store's explicit choice.** The store owner picks a single method in the admin — Google Tag Manager (recommended) or GA4 — and the storefront loads **only** that one; the other tag never loads, even if a stale id is still saved (Google recommends against running both). Either way the same e-commerce `dataLayer` events fire, so your theme does nothing differently.
- **Microsoft Clarity** loads the same consent-gated way. A pasted Clarity script wins over a project id.

### E-commerce events (automatic)

The platform pushes standard [GA4 e-commerce](https://developers.google.com/analytics/devguides/collection/ga4/ecommerce?client_type=gtm) events to the `dataLayer` for you — a theme assembles **none** of them, so any GTM / GA4 tag or Google Ads conversion works out of the box.

- **Browsing events** fire automatically as the visitor moves through the store: `view_item_list` (catalog + category listings), `view_item` (product page), `view_cart` (cart page) and `begin_checkout` (checkout page). Each carries the relevant products as GA4 `items`. Empty carts emit no `view_cart` or `begin_checkout` event and do not reuse products from a previous page.
- **Interaction events** fire as the visitor acts: `add_to_cart` and `remove_from_cart` ride the cart AJAX runtime, so the default add / remove forms need no extra markup; `select_item` fires when a product in a list is clicked (see the opt-in hook below).
- **`purchase`** — the conversion Google Ads needs. It is pushed **exactly once** on the order-confirmation page after checkout (works for logged-in customers and guests, and survives the payment-provider round-trip). It **never re-fires** on refresh or when the order is viewed again later, so revenue is never double-counted. It carries the order id, value, tax, shipping, currency and line items.
- **Item fields.** Every product in an event's `items` array carries `item_id` (SKU, falling back to the id), `item_name`, `price` and `quantity`, plus — when the data exists — `item_category` (the product's primary category), `item_variant` (a configurable product's chosen options, e.g. `Red / XL`) and `item_brand`. **Brand** is read from a product attribute: the store owner names it in the admin (the `item_brand_attribute` setting), and the platform otherwise falls back to an attribute whose code is `brand` or `manufacturer`. You wire none of this — the platform fills the fields from the catalog.
- **Clean events.** The platform clears the previous `ecommerce` object (`dataLayer.push({ ecommerce: null })`) before every event, per Google's guidance, so values never leak between events. If you inspect the `dataLayer` in the console you will also see GTM's own `gtm.uniqueEventId` on each entry — that is GTM's internal bookkeeping, **not** something the storefront pushes; don't add it yourself.

No personal data is ever put in the `dataLayer`, and prices honour the same visibility rules as the rest of the storefront.

### Opting a product card into `select_item`

`select_item` fires when a visitor clicks a product link inside an element carrying the `data-analytics-item-*` attributes. The default theme's `product-card` already includes them; if you author your own card markup, add them to its root element so clicks are tracked:

```blade
<article
    data-analytics-item-id="{{ ($product->sku ?? '') ?: ($product->id ?? '') }}"
    data-analytics-item-name="{{ $product->name ?? '' }}"
    data-analytics-item-category="{{ data_get($product, 'categories.0.category.name') ?? data_get($product, 'category.name') ?? '' }}"
    @if($canSeePrices) data-analytics-item-price="{{ data_get($product, 'finalPrice.price') ?? data_get($product, 'specialPrice.price') ?? data_get($product, 'price.price') ?? '' }}"@endif
>
    <a href="@routeUrl('store.product', ['identifier' => $product->id])">…</a>
</article>
```

Only `data-analytics-item-id` (or `data-analytics-item-name`) is required; `data-analytics-item-category` is optional and enriches the click, and the price is omitted when prices are hidden. `select_item` carries the id, name, category and price — the higher-signal server events (`view_item`, `add_to_cart`, `view_cart`, `purchase`) additionally carry brand and variant. `add_to_cart` / `remove_from_cart` need no such hook — they ride the platform cart forms.

### Custom events & GTM tracking

The platform pushes the e-commerce funnel above; **everything else is tracked in Google Tag Manager**, not in theme code. GTM's own triggers (clicks, form submissions, element visibility, …) capture any interaction — as long as they can target the element.

> **Rule — every action needs an `id`.** A custom theme MUST give every actionable element a stable, unique, descriptive `id`: buttons, links (`<a>`), `<form>`s and their submit controls, and anything a marketer might want to measure (a "Request demo" button, a newsletter form, a `tel:` / `mailto:` link). Without an `id`, GTM can't reliably target the action and it can't be measured. Example: `id="request-demo"`, `id="newsletter-form"`, `id="header-phone-link"`.

If a theme really needs to emit its own event (e.g. `generate_lead` after a successful AJAX submit), push straight to the data layer — the platform adds nothing on top:

```blade
<script type="module">
    // window.dataLayer exists once @storefrontAnalytics has run (analytics enabled).
    window.dataLayer?.push({ event: 'generate_lead', form_name: 'Demo Request' });
</script>
```

The theme owns whatever it pushes.

### Styling the consent modal (optional)

The modal renders with sensible defaults, so you can ship a theme without touching it. To restyle it, target these semantic classes in your `assets/css/storefront.css`:

- `.storefront-consent` — the full-screen overlay
- `.storefront-consent__panel` — the dialog card
- `.storefront-consent__title` · `.storefront-consent__description`
- `.storefront-consent__actions` · `.storefront-consent__accept` · `.storefront-consent__reject`

### A "Manage cookies" control (optional)

To let visitors reopen the consent choice (e.g. a footer link), add `data-storefront-consent-open` to any button or link — the runtime opens the modal on click and degrades to nothing with JS off:

```blade
<button type="button" data-storefront-consent-open>@t('Cookie settings')</button>
```

`window.StorefrontConsent` is also exposed (`.open()`, `.accept()`, `.reject()`, `.status()`) for use from your own inline module.

> **Consent is the store owner's legal responsibility.** The platform provides the gate; the store owner must ensure their GTM / GA4 / Ads setup complies with the rules for their market (e.g. GDPR, Google Consent Mode).

---

## 9.16 Slots (`@storefrontSlot`)

A **slot** is a named region the core theme exposes via `@storefrontSlot('key')`. It has two independent fills, rendered together:

1. **Module contributions** — shipped by **optional platform modules** rather than the core storefront (for example, a module that maps a customer-specific SKU to each product). The theme doesn't hard-code any module; each installed module fills the slots it cares about.
2. **Owner-authored content** — CMS content a shop manager assigns to the slot key in the admin block builder, resolved for the current tenant + locale.

You don't create or wire slots; the core theme already places them. A normal slot with no module installed and no content assigned renders **nothing**, so it can sit in the markup unconditionally. A paired default slot instead renders the Blade enclosed by `@startStorefrontSlot` / `@endStorefrontSlot` until owner-authored content replaces it.

### What you get for free

The bundled default theme already places every slot, so a fresh theme (or one that extends the default partials) inherits all module contributions automatically — you do nothing. A module renders its own markup (its own blade, shipped inside the module), styled to sit naturally next to the surrounding content.

### Available slots

| Slot | Where it renders | Variables in scope |
| --- | --- | --- |
| `product.card.meta` | Product card, under the SKU (catalog / category listing) | `$product`, `$store`, `$locale`, … |
| `product.detail.meta` | Product detail page, under the SKU | `$product`, `$store`, `$locale`, … |
| `account.dashboard` | Signed-in customer account overview | Optional contributions for the signed-in customer, including TicketingHub waiting-list offers |
| `product.purchase.fields` | Inside the product page's `cart-add` form (after the quantity) and the variant table's `cart-bulk-add` form (above the submit) | `$product`, `$selectedVariant`, `$store`, `$locale`, … |
| `cart.line.meta` | Cart line item, under the SKU | `$line` (the cart line array), `$store`, … |
| `order.line.meta` | Account order detail, in the SKU cell | `$item` (the order line model), `$store`, … |
| `account.nav` | Account sidebar, above the sign-out separator | `$active` (the current section key), `$store`, … |

A module receives the surrounding surface's variables plus whatever it computes itself, so its override blade can read e.g. `$product` or `$line` directly.

`product.purchase.fields` is where a module collects purchase-time input (for example Individual Options: engraving text, print position). Keep the slot **inside** both cart forms: the module renders its fields and one hidden `configuration` input, never a `<form>` of its own, and the theme's normal add-to-cart submit posts them. A theme without this slot cannot sell products that require options: adding one returns the server message "Please choose the options for this product before adding it to the cart." Product cards must not quick-add such products — the default theme shows **Choose options** for every id in `$configurationRequiredProductIds` and links to the product page.

`account.nav` is the one slot a module uses to add a **page** rather than a detail: it contributes the sidebar link, and registers the page itself through `StorefrontRoutes::extendAccount()` so the route inherits the tenant host, the locale prefix and the signed-in-customer guard. A module entry is expected to match the theme's own nav links, and reads `$active` to know whether it is the current section — see McpHub's `storefront/account-nav.blade.php` for the shape.

### Owner-authored content slots

Owner content resolves current page + current locale, current page + no locale, `global` + current locale, then `global` + no locale. Global fallback also applies to page-declared slots. A `content-top` record published under `global` can appear on every page declaring that key. Use the exact scanned page key for template-specific content, including `__content-listing`, `__content-detail` and `__custom-page`.

Content templates share slot content across their routable content types. The Theme Pages editor lets you select a preview type and opens its actual listing URL or a public example entry. Preview selection does not change slot scope. CMS pages are edited individually through Pages; their shared shell is hidden from Theme Pages.

Besides module contributions, a slot also renders any CMS content a shop manager has assigned to its key in the admin block builder (for the current tenant + locale). Slots are discovered automatically by scanning `@storefrontSlot('key')` across the theme's blades — that scan is the source of truth, so `theme.json`'s `"slots"` map is informational only. The bundled theme gives **every** editable page a consistent pair of owner regions plus a few page-specific zones, which powers the admin "Theme Pages" area:

- `content-top` / `content-bottom` — the standard top-of-content and bottom-of-content regions on **every** editable page: catalog (`products`, `product`, `categories`, `category`), `cart`, `checkout`, `favorites`, all account pages (`account/index`, `account/profile`, `account/orders`, `account/order`, `account/shipping-addresses`, `account/billing-addresses`, `account/quick-order`, `account/catalog-export`), `__custom-page`, `proposal-preview`, `guest-order`, `customer-selection`, and the auth pages (`login`, `register`, `forgot-password`, `reset-password`, `verify-email`, `logout` — top only).
- `hero` — a **full-width** banner rendered **above the breadcrumbs** (via the layout's `@yield('hero')`, filled per page by `@section('hero')`) on the catalog pages `products`, `categories`, `category`, `product`.
- `announcement`, `footer-note`, `footer.promo` — site-wide (the `global` page): the top announcement bar and additive footer zones, declared in the shared layout / footer.
- `footer` — the complete site-wide footer. It is a paired default slot: the shipped footer renders until a manager saves owner-authored content, which replaces the whole default block.
- `catalog.sidebar` (products, above the filter card) and `cart.promo` (cart) — page-specific extras. A page-specific slot must sit at a position `content-top` / `content-bottom` do not already occupy, otherwise the editor shows two indistinguishable regions.

> The self-contained error pages (`not-found`, `error`) carry **no** slots on purpose — they must never touch the database.

These promo/banner zones are self-serve: a manager schedules (start/end) and targets (all / customer group) each widget in the builder, and images below the fold lazy-load. An unassigned, expired or off-audience zone renders nothing, so it can be placed unconditionally.

Declare a content slot by simply placing `@storefrontSlot('key')` in the blade — the scanner discovers it, no `theme.json` edit required. A slot in the shared **layout** is a `global` (site-wide) slot; a slot in a **page** blade is scoped to that page, and the same key (e.g. `content-top`) can be reused across pages because each page resolves its own content. It renders nothing until content is assigned.

### Declaring a theme-default slot

Use the paired form when the theme must ship working Blade that a manager can replace as one editable region:

```blade
@startStorefrontSlot('footer')
    <footer>Theme-provided footer</footer>
@endStorefrontSlot
```

- The slot key must be a string literal and the pair must be balanced in the same Blade file.
- The enclosed default is ordinary theme Blade and must pass every normal safety rule.
- Module contributions render before either the default or the owner-authored replacement.
- In the Theme Editor, the default remains visible as a selectable backdrop. The first live fragment replaces it; **Reset to theme default** deletes every locale variant of the owner content and reloads the storefront preview so Blade renders the default again.
- A layout paired slot is global and can be edited from any Theme Editor page that uses that layout. It does not make an otherwise slotless page appear in the page list.

The default theme's `footer` pair encloses `footer.promo` and `footer-note`. Replacing `footer` therefore removes those nested regions from the rendered page. Existing `footer.promo` or `footer-note` content is not migrated into the replacement; recreate anything still needed inside the new `footer` builder content before publishing it.

### Declaring slot context (builder data binding)

When a slot sits inside a loop or a record surface (a product card, a product detail page), the Theme Editor needs to know which Blade variables the slot exposes so an author can bind widgets to them ("From slot context"). Declare that with an optional **config object** as the second argument:

```blade
@storefrontSlot('product.card.meta', [
    'context' => [
        'product' => 'product',
    ],
])
```

- The outer argument is a PHP assoc array (the Blade equivalent of a JS object). Supported top-level keys are `context` for data bindings and `menu` for menu-position metadata; other keys are ignored.
- Inside `context`, key = the Blade variable already in scope (`$product`), value = the field-catalog schema key (`product`, `category`, `order`, `store`, `me`, `cart`). Shorthand `'product'` (list form) means schema = variable name.
- The `context` declaration only describes Theme Editor bindings; it does not change the view data available to the slot. Menu-position metadata has separate rendering behavior, including the `fallback_key` behavior described below.
- An undeclared slot simply offers no slot context in the picker (page-level context like `me` / `cart` / `store` still applies).

The default theme declares product context on `product.card.meta` and `product.detail.meta`.

### Restyling a module's contribution (optional)

If you want a module's output to look different, override its blade — without touching the module — by shipping:

```
modules/<module-slug>/<view>.blade.php
```

Your file replaces the module's default blade for that slot. It receives the same variables the module passes to its blade (the surrounding scope **plus** the module's own values, e.g. a customer SKU string). To discover the exact `<module-slug>`, `<view>` name and the variables a specific module exposes, consult that module's documentation — the platform's slot list above only defines *where* a slot renders, not *what* each module puts in it.

The same authoring rules apply to these override files as to any other theme blade: the forbidden directives/functions/facades (§4–§8) are enforced, and both path segments must be lowercase and dash-separated (one nested level, `modules/<slug>/<view>.blade.php`).

---

## Menu-capable theme positions

Storefront Builder → Menus → Menu positions assigns reusable navigation to actual slots. Declare a literal `menu` object in the slot configuration, alongside optional `context`:

```blade
@startStorefrontSlot('header.navigation', ['menu' => ['label' => 'Main navigation', 'orientation' => 'horizontal', 'depth' => 3]])
    @include('partials.nav')
@endStorefrontSlot
```

Use literal metadata values. Orientation is horizontal or vertical; depth is 1–6. Optional `parent_slot` identifies a region whose replacement shadows this position. Optional `fallback_key` inherits a different menu position when this slot has no eligible owner document. Both are literal slot keys. The metadata decorates real declarations; `theme.json` remains informational. Uploaded themes are scanned through effective inherited page/layout/includes so partial-only overrides can remove positions.

The default theme declares `header.navigation`, `header.mobile-navigation`, `footer.account`, `footer.shop`, `footer.support`, `footer.legal`, `catalog.sidebar-navigation` and `content.sidebar-navigation`. The mobile position inherits the main assignment; an explicitly empty published mobile document suppresses that inheritance. Footer columns belong to the parent `footer` region. Catalog/content sidebars are page-scoped; header/footer positions are layout-scoped. Header and sidebar navigation remains usable without JavaScript.

Assignments are ordinary Slot builder documents. The position editor supports an optional heading above the menu; horizontal menus can optionally display scroll arrows. Resolution follows page+locale, page+neutral, global+locale, global+neutral. The administration screen shows inherited sources, page overrides, custom documents, unavailable positions and shadowed columns. Menu edits update every use immediately; assignment changes require the corresponding slot permissions. The simple position editor cannot silently replace custom content, and stale fingerprints return 409. Reset removes only the chosen scope. Theme changes preserve assignments for currently unavailable positions.


## POS Hub extension slots

The generic `header.actions` slot displays an entry link for authorized sellers when POS Hub is installed. A POS theme renders `@storefrontSlot('pos.head')` in the layout head for application metadata and Home Screen icons, and `@storefrontSlot('pos.workspace')` in the body for the workspace. Sales require an online connection.

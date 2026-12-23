# Blanxer API — captured request/response shapes

These were captured from a live `Add Product` walkthrough using a fetch interceptor in the dashboard tab. Use them as the source of truth when constructing payloads.

## Auth

- Token in `localStorage.blanxer_access_token` (Bearer JWT, ~407 chars).
- Sent as `Authorization: Bearer <token>` header.
- Token refresh seems to happen automatically while a tab is open; expired tokens (401) require a tab reload.
- Store ID also lives in `localStorage.current_store_id`.

## Endpoints used by the upload flow

### `POST https://api.blanxer.com/product/{store_id}`

Creates a product. Channel codes: `1=All, 2=Website, 3=POS`.

**Request** (only required fields shown — the full payload sent by the UI is in `SKILL.md`):
```json
{
  "name": "TEST_CLAUDE_DELETE_ME_002",
  "channel": 3,
  "price": 1234,
  "compare_at_price": 0,
  "cost_per_item": 0,
  "weight": 0,
  "quantity": 0,
  "showVariant": false,
  "showColorPreview": false,
  "continue_selling": true,
  "slug": "", "brand": "", "categories": [],
  "description": "", "long_description": "",
  "images": [], "image_urls": [],
  "sku": "", "color_name": "", "size_name": "",
  "color_codes": [], "colors": [], "sizes": [],
  "variants": [], "custom_fields": [], "tags": [],
  "releaseDate": null, "similar_products": []
}
```

**Response** (200, truncated):
```json
{
  "success": true,
  "product": {
    "name": "TEST_CLAUDE_DELETE_ME_002",
    "slug": "test_claude_delete_me_002",
    "store": "507f1f77bcf86cd799439011",
    "price": 1234,
    "compare_at_price": 0,
    "cost_per_item": 0,
    "channel": 3,
    "status": "Active",
    "_id": "6a003959d4d079c38b896079",
    "created_at": "2026-05-10T07:52:57.002Z",
    "updated_at": "2026-05-10T07:52:57.002Z"
  }
}
```

The `_id` is required for the stock-in step. Also note `barcode` is auto-assigned, and `slug` is auto-derived from the name unless you pass one explicitly.

### `GET https://api.blanxer.com/inventory/outlets/{store_id}`

Returns the list of outlets configured for the store. Use this to resolve a human outlet name like "Main Branch" to its `_id`.

**Auth**: `authRoleCheck()` — any authenticated store user (owner / manager / csr / viewer). `user_id` is read from the token, not the URL. Handler: `get-store-outlets.ts`, route defined in `inventory/routes.ts:23`. Dev port is `7778`; production base is `api.blanxer.com`.

**Response shape**:
```json
{
  "outlets": [
    {
      "_id": "...",
      "store": "...",
      "name": "Main Branch",
      "address": "...",
      "contact_name": "...",
      "contact_number": "...",
      "status": "active",
      "created_at": "...",
      "updated_at": "..."
    }
  ],
  "allowed": [
    { "_id": "all", "name": "All Outlets" },
    { "_id": "...", "name": "Main Branch" }
  ],
  "inventory_roles": ["stock_in", "..."],
  "isOwner": true
}
```

**Which field to use for the upload flow:**
- `outlets` — every location in the store (full detail incl. address, status). Fine for matching by name if the caller is the store owner.
- `allowed` — locations the current user is scoped to (StoreUser.inventory_outlets). Owners and users with `'all'` also get a synthetic `{_id: "all", name: "All Outlets"}` entry. **For a non-owner user, always filter against `allowed` — matching an outlet that isn't in `allowed` will 403 on stock-in.**
- `inventory_roles` — the current user's inventory permissions. `stock_in` must be present for the second POST to succeed.
- `isOwner` — shortcut; if `true`, `allowed` == `outlets` (plus the synthetic all-outlets entry).

There are no geo-coordinates on an outlet — `outlet.ts` stores name/address/contact/status (plus `courier_pickup` from store pickup, and, from the multi-outlet release, `city`, `online_buffer`, `delivery_charge` and `courier_bindings`: see "Pooled stock" under Orders). Don't expect `lat`/`lng`.

**Related outlet-management endpoints** (same router, not used by the upload flow):
- `POST /inventory/create-outlet`
- `POST /inventory/update-outlet`
- `POST /inventory/change-website-outlet`

**Per-location inventory quantities** (accept an outlet filter):
- `GET /inventory/list/:store_id`
- `GET /inventory/summary/:store_id`

### `POST https://api.blanxer.com/inventory/stock-in`

Adds initial stock for a product at an outlet.

**Request**:
```json
{
  "store_id": "507f1f77bcf86cd799439011",
  "outlet_id": "507f1f77bcf86cd799439012",
  "reference_number": "",
  "items": [{
    "product_id": "6a003959d4d079c38b896079",
    "variant_id": "",
    "quantity": 7,
    "cost_price": 888,
    "bin_location": ""
  }]
}
```

**Response** (200):
```json
{ "total_items": 7, "total_batches": 1 }
```

The `items` array can take multiple entries — useful if you ever batch the stock-in step (the create step is one product at a time).

## Other endpoints observed (not needed for upload, but useful context)

- `GET /store/{store_id}` — fetches store settings; called frequently as a polling heartbeat (this is the request that floods the network log if you're trying to read it raw).
- `GET /brand/all/{store_id}` — brand list for the brand dropdown.

## Full endpoint reference (2026-07-20; re-verified against `gigbig_backend@origin/dev` 2026-10-07)

> **Read the backend's own `docs/BULK_ENDPOINTS.md`** (in `gigbig_backend`) before any multi-record operation — it is the authoritative spec for `bulk_update`, `bulk_status`, `categories/bulk_seo`, `customers/bulk_create` and `order/bulk_label`, and it is kept current by the backend team.
>
> Re-verified 2026-10-07 and changed since the July capture: `supplier` is now a real field on stock-in; `bulk_update` / `bulk_status` / `seo_audit` / barcode lookup exist on products; `adjust-batch`, `update-batch`, per-product inventory, `pos-list` and batch export exist on inventory; the orders list takes `page`; online orders have returns & exchanges; sell allocation is FEFO; `bulk_edit` takes 3000 rows; `bulk_add` is premium-**or-POS**.

**Auth exchange**

- `POST /api-key/check` — trade `sk_…` key for `{store, token}`. No auth header.

**Products**

- `POST /product/{store_id}` — create. Required body: `name`, `description`, `continue_selling`. Owner/manager roles.
- `DELETE /product/{store_id}/{product_id}` — delete. Owner/manager. Returns `{success: true}`. Only this exact path shape works. From 2026-10-18 a product whose batches still hold stock answers **409** `needs_confirmation` `WRITE_OFF_STOCK` and deletes nothing; on the user's yes resend with `?confirm=WRITE_OFF_STOCK` (the stock is written off, then the product goes).
- `POST /product/{store_id}/bulk_add` — multipart file upload for bulk product creation (alternative to the loop). Gate is now `checkPremiumOrPos()`: any paid web plan **or** a `pos` store.
- `GET /product/pos/{store_id}` — POS product listing.
- `GET /product/{store_id}` — authed admin list, every product regardless of status/channel. **Projection excludes `tags` and `custom_fields`** (`product_list_fields`, `product.service.ts:16`) — ids only for a tag walk.
- `GET /product/{store_id}/{product_id}` — full product doc (`toJSON()` minus `__v`), flat, not wrapped in `{success}`. The read half of any tag edit.
- `POST /product/{store_id}/bulk_update` — **field-level patch for 1–500 products in one call.** Owner/manager, rate-limited by `bulkGuard`. See "Bulk endpoints" below; prefer it over looping the four single-product handlers.
- `POST /product/{store_id}/bulk_status` — `{product_ids: [≤2000], status: "Active"|"Draft"|"Archived"}` → `{success, updated}`. Non-24-hex ids are dropped rather than failing the call; the store is part of the filter so a foreign id is a no-op.
- `GET /product/{store_id}/seo_audit` — one pass over the catalogue with the SEO/content state of every product. Any store role, no params.
- `GET /product/{store_id}/catalog_export` — catalogue export.
- `GET /product/public/barcode/{store_id}?code=<barcode>` — public barcode/alt-barcode lookup (POS scan path). Matches the product `barcode`, `alt_barcode`, or a variant barcode.
- `POST /product/general/{store_id}/{product_id}` — name/description/images/categories. Full write: `long_description` defaults to `""` and `categories` to `[]`, so resend both (and `brand`) or they are wiped. Optional `image_alts` (aligned with `image_urls`; left out = realigned by URL).
- `POST /product/variant_inventory/{store_id}/{product_id}` — variants + pricing + stock (non-advanced stores). Send the full payload plus `expected_quantity` (root and per variant) = the stock you read. From 2026-10-18: unsent fields are left alone, stock moves by `quantity − expected_quantity`, variants match by `_id`, and dropping a stocked variant answers 409 `REMOVE_STOCKED_VARIANTS` (resend with `confirm: [code]` on the user's yes). See SKILL.md handler #2.
- `POST /product/custom_fields/{store_id}/{product_id}` — **tags**, custom fields, similar products, release date. See "Product tags" below.
- `POST /product/status_metadata/{store_id}/{product_id}` — `status`, `seo_title`, `seo_description`, `seo_image`, `desc_page` only. No `tags`, no `release_date`.

### Product tags

Model: `tags: {type: [String], default: []}` (`core/models/product.ts:158`). Exact, case-sensitive tokens; Blanxer treats several of them as behaviour flags.

**Write paths — only two:**

1. **Create** — `POST /product/{store_id}` with `tags: [...]` in the body. `add-product.ts` destructures only `name, store_id, brand, variants, quantity` and spreads `...rest` into the new Product, so `tags` lands verbatim.
2. **Edit** — `POST /product/custom_fields/{store_id}/{product_id}`, owner/manager (`authRoleCheck('owner','manager')`).

```json
{
  "tags": ["seller:acme", "coming_soon"],
  "custom_fields": [],
  "similar_products": [],
  "release_date": "2026-09-01T00:00:00.000Z"
}
```

**⚠ Full-replace semantics.** Schema (`edit-product-custom-fields.ts:14-17`):

```
similar_products: z.string().array().default([]),
tags:             z.string().array().default([]),
custom_fields:    z.any().array().default([]),
release_date:     z.string().optional()
```

All three arrays default to `[]`, and the handler does a flat `updateOne({custom_fields, tags, search_key, similar_products, release_date: release_date ?? undefined})`. Posting `{"tags": [...]}` alone therefore **wipes `custom_fields` and `similar_products`**. Read the product first and echo all three back. `release_date` is the only safe omission (`?? undefined` → mongoose skips it).

Side effects of the handler: recomputes `search_key` via `generateProductSearchKey`, and calls `cacheHandler.clearCache(store_id)`.

**Colon exclusion from search.** `generateProductSearchKey` (`product/task/utils.ts:25-26`):

```
const tags = priorityPayload?.tags || product?.tags || [];
const filteredTags = tags?.filter((el: string) => !el.includes(':'));
```

Any tag containing `:` is dropped before `search_key` is assembled. `key:value` and `seller:<name>` tags are facets, deliberately invisible to text search.

**Tag vocabulary** (dashboard tag-docs modal, `BlanxerDashboard/src/features/add_product/ui/AddCustomField.tsx` → `tagGroups`):

| Tag | Effect |
|---|---|
| `coming_soon` | "Coming Soon" label, Add-to-Cart disabled on grid + detail. |
| `no_price` | Hides price, compare price, discount badges. |
| `show_color_chips` | Colour chip dots on cards (needs hex colour variants + "Show color preview"). Read in `site_builder/ui/ProductGrid.tsx:55`. |
| `team_order` | Team/group ordering mode on the detail page. |
| `main` | Sorts first under auto-sort. |
| `rd_<Label>_<Link>` | Redirect button; `+` = space. `rd_Buy+Now_https://example.com`. |
| `ard_<Label>_<Link>` | Same, alternate button style. |
| `<key>:<value>` | Faceted storefront filter grouped by key. |
| `seller:<name>` | Admin Products page Seller filter; distinct values are scraped from tags (`features/products/index.tsx:191-236`), so spelling must be consistent. |
| `mirrago_tryon` | Virtual Try-On button; requires the Mirrago plugin. |

**Not available for tags:**

- `POST /product/{store_id}/bulk_add` — fixed column list (`bulk-product-add.ts`), no `tags`. Capped at 3000 rows.
- `POST /product/{store_id}/bulk_update` — **does** take `tags` in `set`, and replaces the array. The preferred bulk tag writer.
- `POST /product/{store_id}/bulk_edit` — fixed column list (`bulk-product-edit.ts`: `id, vid, product_name, variant_name, price, crossed_price, weight, sku, exim_code, alt_barcode`), no `tags`. Rows missing any listed column are silently filtered out. Capped at **3000 rows** (raised from 500).
- `GET /product/p/public/{store_id}` returns `tags` but is response-cached and filters to `status === 'Active' && channel != 3` — unusable for a full-catalogue tag audit on a POS store.

**Bulk recipe (catalogue-wide tag add/remove):**

1. `GET /product/{store_id}` → ids (+ name/status/channel for filtering).
2. Per product: `GET /product/{store_id}/{product_id}` → current `tags`, `custom_fields`, `similar_products`.
3. Compute the new tag set (union / subtract / replace).
4. Skip the POST when the set is unchanged — avoids needless cache churn.
5. `POST /product/custom_fields/{store_id}/{product_id}` with all three arrays.
6. Re-`GET` a sample to verify.

`scripts/manage_tags.py` implements exactly this, dry-run by default.

**Inventory / outlets**

- `GET /inventory/outlets/{store_id}` — list outlets + `allowed` scope + `inventory_roles` + `isOwner`.
- `POST /inventory/create-outlet` — needs `create_outlet` role. **Outlet limit (multi-outlet release):** a per-store limit set by Blanxer super admin (`store.limits.outlet_limit`, default 3), counted over **all** outlets, active or not. Over it: 400 `{ message: "Your plan allows 3 outlets. Contact Blanxer support to add more.", error_code: "OUTLET_LIMIT", limit, count }`. Existing outlets are kept; only creating more is blocked. The old `key` body field is dropped (sending it does nothing). Don't retry: tell the user to ask Blanxer support.
- `POST /inventory/enable` — flip store into advanced-inventory mode. **Platinum or POS plan** (`canUsePos`). **NOT bodyless** — takes the outlet fields below. **One-way**: seeds `OPENING_BALANCE` batches from current `quantity` / `variants[].quantity`, sets `website_outlet`, `use_advanced_inventory=true` and (from 2026-10-18) `advanced_inventory_at`. Two high-volume store ids are blocked (BETA). From 2026-10-18 it reuses a store's single existing outlet instead of failing, can be retried, counts stock already in batches once, and works every total out from the batches; with several outlets and no website outlet it asks to pick one first. Body:
  ```
  { "name": "Main Branch", "address": "...", "contact_name": "...", "contact_number": "...", "status": "active" }
  ```
  **Never auto-enable** — a manual owner action. Skill should only detect current mode and branch.
- `POST /inventory/stock-in` — add stock to an outlet. Body: `{store_id, outlet_id, reference_number?, batch_code?, supplier?, items: [{product_id, variant_id?, quantity, cost_price, expiry_date?, mfg_date?, bin_location?}]}`. Response: `{total_items, total_batches}`. **`supplier`** (optional, top-level — one stock-in is one delivery from one supplier) writes `Batch.supplier`, a real ref that `GET /inventory/batch?supplier=` filters and populates. There is no `supplier_ref` field on `Batch`; anything sent under that name has always been dropped silently. Linking a supplier here does **not** post to their ledger. From 2026-10-18: optional **`client_request_id`** (the same id again = answered from the first, nothing added: reuse it on a retry); every item must be a product of this store; a product with variants needs one of its `variant_id`s (its only variant is used when it has one, else "Pick a variant for "X" (S, M)"); a product without variants takes none; `quantity` is a whole number.
- `POST /inventory/bulk-stock-in` — many SKUs, one outlet, one request (≤1000 items). Also accepts `supplier`, and `client_request_id` (each 200-item chunk keyed from it, so a re-sent upload skips chunks that went through). Store id goes in the **body**, not the URL.
- `POST /inventory/transfer-stock` — move between outlets. Both outlets must belong to the store. Takes `client_request_id`.
- `POST /inventory/write-off` — damage / loss. Takes `client_request_id`. A write-off of more than a batch holds is refused and nothing in the request moves.
- `POST /inventory/adjust-batch` — **raise one existing batch's on-hand in place** (count correction), instead of spawning a new batch. Body `{store_id, outlet_id, batch_id, quantity (≥1), subtype: "COUNT_CORRECTION"|"SYSTEM_FIX", reference_number?}`. Needs the `stock_in` inventory role. Transactional; writes the ledger + movement log. Decreases still go through `/write-off`. Takes `client_request_id`.
- `POST /inventory/update-batch` — edit a batch's **descriptive** fields only: `{store_id, outlet_id, batch_id, mfg_date?, expiry_date?, bin_location?}`, each `null` to clear, omitted to leave alone. Never quantity (that would let Batch / StockLedger / Product counters diverge) and never `batch_code` (it's the supplier's lot id). Writes no ledger row, needs no transaction. `outlet_id` is both the role scope and a re-check against the batch, so a caller can't edit a batch in an outlet they don't hold.
- `POST /inventory/update-outlet` — needs `update_outlet` role. Multi-outlet release adds optional `city` (must be a store delivery place, else 400 `OUTLET_CITY_INVALID`), `online_buffer` (int 0..9999) and `courier_bindings` (whole array replaced). See "Pooled stock".
- `POST /inventory/change-website-outlet` — repoint `store.website_outlet`; needs `update_outlet`.
- `GET /inventory/list/{store_id}?outlet=<id>` — current on-hand per outlet. Shows every product ever stocked at the outlet, **zero-stock rows included**. Filters: `page`, `per_page` (≤100), `product_id`, `variant_id`, `category`, `q` (product name or SKU, product or variant), `movement=dead|fast`, `stock_status=IN_STOCK|LOW_IN_STOCK|OUT_OF_STOCK` (applied to the summed stock after grouping), `sort=recent|stock_asc|stock_desc|value_desc|sold_recent|sold_oldest` (`sold_oldest` puts never-sold stock first).
- `GET /inventory/list/{store_id}` also takes `received_from` / `received_to` (`YYYY-MM-DD`): only stock received in those days.
- `GET /inventory/summary/{store_id}` — overview cards, built from the same thresholds as the list so the counts always agree. Returns `total_value`, `total_cost`, `total_skus`, `total_qty`, `stock_health{out_of_stock, low_stock, dead_stock, dead_stock_cost}`, `stock_movement{fast_moving, expiring_soon, expired}`, `top_value[]`, `slow_stock[]`, `write_offs{days, items, cost, by_reason[]}`, `value_trend[]`, `thresholds{…}`, `updated_at`.
- **Shared thresholds** (`features/inventory/constants.ts`) — quote these rather than inventing your own: low stock ≤ **10** units (and > 0), slow/dead = no sale in **90** days (or never sold), fast-moving = sold within **7** days, expiring soon = within **30** days. Timezone for day bucketing is `Asia/Kathmandu`.
- `GET /inventory/stock-movement-logs/{store_id}` — full movement history. Needs `get_stock_movement`.
- `GET /inventory/stock-movement-detail/{store_id}/{sm_id}` — one movement's lines.
- `GET /inventory/pos-list/{store_id}` — POS-only inventory list (drops web-only and non-Active products). Gated by `checkPosPlan`.
- `GET /inventory/product/{store_id}/{product_id}?outlet=&days=30|90|180|365` — **one product's full inventory picture**: stock by outlet, what came in and went out over the window, sales costed at the true batch each unit came from, batch age and expiry, cost by supplier, and the latest movements. Four parallel reads, cached 10 min in Redis. Only meaningful on advanced-inventory stores, and only back to the day it was enabled (`data_since` in the response).
- `GET /inventory/export/{store_id}?outlets=&stock=all|in_stock|zero&include_inactive=1` — every batch as Excel. Owner/manager; token may be passed in the query so it can open in a tab.

**Advanced-inventory detection — two conditions, both required**

```
isAdvancedInventory = store.use_advanced_inventory === true  &&  !!store.website_outlet
```

The flag alone is not enough. `website_outlet` is set as a side-effect of `POST /inventory/enable`, so a store with `use_advanced_inventory=true` but no `website_outlet` is in a broken/half-migrated state — treat as non-advanced.

**Advanced-inventory path (Platinum + `website_outlet` present):**

- `POST /product/{store_id}` — `quantity` in body is forced to 0 and `inventory_summary` emptied.
- Stock enters via `POST /inventory/stock-in` (creates a Batch, increments `inventory_summary.stock_on_hand` and `product.quantity`).
- Verify via `/inventory/list`, `/inventory/summary`, `/inventory/batch` (all batch-based).
- Adjust later via write-off / transfer / stock-in on the ledger.
- Editing quantity through the product-edit endpoint is **ignored** in this mode.

Flow:
1. `POST /api-key/check` → `{token, store._id}`
2. `GET /store/{store_id}` → confirm `plan === "platinum"` AND `use_advanced_inventory && website_outlet` (do NOT auto-run `/inventory/enable` — see its entry above)
3. `GET /inventory/outlets/{store_id}` → pick `outlet_id`
4. `POST /product/{store_id}` (quantity forced to 0)
5. `POST /inventory/stock-in` with the outlet
6. `GET /inventory/list/{store_id}` to verify

**Non-advanced path (every non-Platinum store + Platinum stores that haven't enabled — the common case):**

- `POST /product/{store_id}` — `quantity` (and each `variants[].quantity`) is **applied directly**. Done. No outlets, no batches, no stock-in call needed.
- Adjust stock later via `POST /product/variant_inventory/{store_id}/{product_id}` (`edit-product-variant-inventory.ts`) — sets the **absolute** root `quantity` and per-variant `quantity`. Owner/manager. This is the non-advanced equivalent of stock-in/write-off/adjust; it's a set-to-value, not a delta.
- **Stock is INVISIBLE to `/inventory/list`, `/inventory/summary`, `/inventory/batch`** — those read the `Batch` collection which is empty for non-advanced stores. Use `GET /product/pos/{store_id}` or `GET /product/{store_id}/{product_id}` to verify quantity instead.
- Barcode: `GET /product/generate_barcode/{store_id}/{print_id}` (simple mode) reads `product.quantity` directly. `generate_barcode_quantity` still works if you pass explicit `quantities` map.

Flow:
1. `POST /api-key/check` → `{token, store._id}`
2. `GET /store/{store_id}` → confirm not-advanced
3. `POST /product/{store_id}` **with `quantity` and `variants[].quantity` set** — that's the whole stock step
4. Verify via `GET /product/pos/{store_id}` or `GET /product/{store_id}/{product_id}`
5. Later adjustments: `POST /product/variant_inventory/{store_id}/{product_id}` with absolute quantity

**Universal limits (every plan):** 500 variants / product, SKU uniqueness within store, advanced-inventory availability.

**Non-premium-only cap:** 15 products total per store. Lifted by any of the 5 paid plans — see "Plan tiers and gates" below.

**Cloudflare shielding:** mutating endpoints (POST/DELETE on product/inventory routes) require browser-like headers (`User-Agent`, `Origin`, `Referer`, `Accept*`) or return `403 error code: 1010`. See `SKILL.md` for the exact header set.

## Plan tiers and gates

Read `.plan` from `GET /store/{store_id}`. `isPremiumStore(plan)` returns `true` if the plan is any of the 5 paid codes:

| Code (`store.plan`) | Display name |
|---|---|
| `pos` | POS |
| `basic` | Basic |
| `premium` | Premium |
| `platinum` | Platinum |
| `plus` | Business Plus |

**"Non-premium" = empty / undefined `.plan`** (free tier, lapsed subscription, or trial without a paid plan attached). NOT "basic-tier" — `basic` is a paid plan and counts as premium for these gates.

**What non-premium (no paid plan) loses** — every one throws `not_allowed` / an upgrade error for a plan-less store:

| Capability | Source |
|---|---|
| Products capped at 15 total | `add-product.ts:70` |
| `POST /product/{id}/bulk_add` (multipart bulk upload) | `checkPremiumOrPos()` — a `pos`-tier store now passes too |
| Product Excel export (`export_all`, `export_edit`) | export tasks |
| Order Excel export | export-order tasks |
| SMS feature | `enable-sms.ts:72` |
| Invite staff users at all | `store.routes inviteUser` |
| Files / folders (create, list, folder files) | `file.routes` |
| Delivery charge set / read | `store.routes` |
| Add-ons: Blanxer Pay, SMS, eSewa, eSewa SCD | `shouldCheckPremium` |

**Differences among the 5 paid plans:**

Staff-user limits (`store.controller.ts:186`):

| Plan | Max staff users |
|---|---|
| Basic | 5 |
| Premium | 20 |
| Platinum | 50 |
| POS / Business Plus | not capped in this check (effectively unlimited) |

Blanxer-Pay service charge (`payment.service.ts:42`) — applied only to Blanxer-Pay gateway transactions. Store's own gateway = 0% regardless of plan:

| Plan | Service charge |
|---|---|
| Platinum | **2.75%** (lowest) |
| Premium | 3.0% |
| Business Plus | 3.0% |
| POS / Basic / default | 3.9% |

**Not plan-gated (universal to every store):**

- 500 variants per product.
- Store-wide SKU uniqueness (base + variant).
- Core `POST /product`, image upload, supplier CRUD, category CRUD — all available on any plan (subject only to the 15-product cap for plan-less stores).

**Plan-gated features that are easy to miss:**

- **Advanced inventory** (`POST /inventory/enable`) — **Platinum-only** (`if (!['platinum'].includes(plan)) throw`). NOT toggleable on other paid plans. Also one-way + creates an outlet + migrates existing quantity into `OPENING_BALANCE` batches. See the `/inventory/enable` entry.
- Once a store is in advanced-inventory mode, `stock-in`, `write-off`, `transfer-stock`, `/inventory/list`, `/inventory/summary`, `/inventory/batch` all become the source of truth. Before advanced-inventory (or on any non-Platinum store), these endpoints work but read from an empty Batch collection — stock lives directly on `product.quantity` / `variants[].quantity` instead.

**Agent preflight logic for uploads:**

1. `GET /store/{store_id}` → read `.plan`.
2. If `.plan` is empty → non-premium. `GET /product/pos/{store_id}` to count existing products. If `existing + planned_batch > 15`, warn and stop; don't partial-upload (leaves orphan products with no batches).
3. If `.plan` is any of the 5 codes → treat as unlimited for products; `bulk_add` and Excel exports are allowed.
4. 500-variant and unique-SKU limits apply on every plan — validate the source file for these regardless.
5. Don't surface payment-charge or staff-limit differences during an upload; only if the user asks about plans, staff, or charges directly.

## Categories (embedded on the Store, optional in upload flow)

**Categories are NOT a separate collection.** They're subdocs on the Store document: `store.categories[]`. This shapes every "list" and "check" op — you read them by fetching the store, not from a `/categories` endpoint.

**Each category shape** (from `GET /store/{store_id}` → `.categories[]`):

```jsonc
{
  "_id": "...",
  "name": "Snacks",
  "slug": "snacks",
  "order": 999,
  "image": "",
  "hide_on_product": false,
  "seo_title": "",
  "seo_description": "",
  "seo_image": "",
  "views": 0
}
```

**Endpoints** (all mounted under `/store`):

| Verb + Path | Purpose | Auth |
|---|---|---|
| `GET /store/{store_id}` → `.categories[]` | List / get / existence-check (client-side match) | any store user |
| `POST /store/{store_id}/add_category` | Create | owner / manager |
| `POST /store/{store_id}/update_category/{cat_id}` | Update fields | owner / manager |
| `DELETE /store/{store_id}/remove_category/{cat_id}` | Delete | owner / manager |
| `POST /store/{store_id}/update_category_order` | Reorder | owner / manager |

**Create body** (only `name` matters; `slug` auto-generates, `parent` optional for sub-categories):

```
POST /store/{store_id}/add_category
{
  "name": "Snacks",
  "parent": "",
  "image": "",
  "hide_on_product": false,
  "seo_title": "", "seo_description": "", "seo_image": ""
}
→ { "success": true, "category": { "_id": "...", "name": "Snacks", "slug": "snacks", "order": 999, ... } }
```

`slug` is auto-derived from `name`; if it collides or equals `new-arrivals`, the server appends random chars. Grab the returned `_id` — this is what `POST /product`'s `categories: [...]` expects.

**⚠ How categories tie into product create — no server-side validation.**

`POST /product/{store_id}` accepts a `categories: ["<cat_id>", ...]` array of ObjectId strings. The handler builds an `id → name` map from the store's categories but **does NOT reject unknown ids** — a bad id is stored as a dangling reference on the product silently, showing as a broken chip in the dashboard. So:

- **Only pass `_id`s you actually resolved from `store.categories[]`.** Never make up ids or reuse ids from a different store.
- **Leave `categories: []` to skip entirely** — safer than guessing.

## Delivery charge (premium-gated, out-of-band from the product flow)

Not part of the upload flow, but documented here because it lives on `/store` and gets asked about. **Both read and write are premium-gated** — a plan-less store gets `not_allowed` on either.

**Read** — `read-delivery-charge.ts`. Auth: any store user (+ premium).

```
GET /store/{store_id}/delivery_charge
→ {
    "defaults": [c0, c1, c2, c3, c4, c5],                           // 6 weight-tier default prices
    "places":  [ ["Kathmandu Inside Ring Road", true, v0, v1, v2, v3, v4, v5], ... ]
  }
```

- Data lives in **DynamoDB** (not the store doc), Redis-cached under `{store_id}_delivery_charge_v3`.
- If never configured, returns a fresh template: `defaults: [0,0,0,0,0,0]` and all ~92 districts pre-listed (from `costCodes`) with values `-1`.
- Auto-migrates the legacy single-price format into this shape on read.

**Update** — `update-delivery-charge.ts`. Auth: owner/manager (+ premium).

```
POST /store/{store_id}/delivery_charge
Content-Type: application/json  + CF browser headers

{
  "defaults": [120, 150, 200, 250, 350, 500],                        // EXACTLY 6 non-negative ints
  "places": [
    ["Kathmandu Inside Ring Road", true, 100, 120, 150, 200, 300, 450],
    ["Pokhara", true, -1, -1, -1, -1, -1, -1],                       // -1 = fall back to defaults[col]
    ...                                                              // at least 2 place rows required
  ]
}
→ { "success": true }
```

**Weight-tier column meaning** (from `CustomDeliveryCharges.tsx`):

| Slot | Weight bracket |
|---|---|
| 0 | 0–1 kg |
| 1 | 1–2 kg |
| 2 | 2–3 kg |
| 3 | 3–5 kg |
| 4 | 5–10 kg |
| 5 | > 10 kg |

Each place row: `[districtName: string, enabled: boolean, ...6 weight-tier prices]`. A value of `-1` in any slot means "inherit `defaults[thatSlot]`" for that district — use it to avoid duplicating numbers.

**⚠ Full-document overwrite, not partial.** The POST **replaces the entire DynamoDB record**. To adjust one charge, always: **GET current → mutate arrays in memory → POST the complete `{defaults, places}` back**. A partial payload wipes what you omit.

**Strict schema validation:**
- `defaults` must be **exactly 6 integers**, each `≥ 0`.
- `places` must have **≥ 2 rows** — validation fails otherwise.
- Each place row must be `[string, boolean, int, int, int, int, int, int]`.

**Non-premium fallback**: plan-less stores can't use `/delivery_charge` at all. They use the legacy flat fields `setting.delivery_charge_valley` and `setting.delivery_charge_out_valley` on the store doc, updated via `POST /store/{store_id}/customization-style` — different endpoint, single-price semantics, no district-per-weight matrix.

**CF**: the POST needs the browser-like headers (`User-Agent`, `Origin`, `Referer`).

## Suppliers (POS-finance, optional in the upload flow)

Mounted at `/pos-finance`. Stock-in and purchase returns take a `supplier` and post to their account by themselves (below).

**Search / list** — `get-suppliers.ts`. Auth: any store user.

```
GET /pos-finance/suppliers/{store_id}?q=<optional case-insensitive name substring>
→ { "suppliers": [ { "_id", "name", "contact_person", "phone", "email", "address", "pan", "opening_balance", "current_balance", "notes" }, ... ] }
```

Omit `q` to list all. Soft-deleted suppliers excluded; sorted by name.

**Create** — `create-supplier.ts`. Auth: **owner / manager only**. `name` is the only required field.

```
POST /pos-finance/suppliers/{store_id}
{ "name": "ABC Traders", "contact_person": "", "phone": "", "email": "", "address": "", "pan": "", "opening_balance": 0, "notes": "" }
→ { "success": true, "supplier": { "_id": "...", ... } }
```

**Update / balance / ledger / entry** (not needed for the upload flow, but useful to know they exist):

- `PATCH /pos-finance/suppliers/{store_id}/{id}` — edit supplier fields.
- `GET /pos-finance/supplier-balance/{store_id}/{id}` — current payable/receivable balance.
- `GET /pos-finance/supplier-ledger/{store_id}/{id}` — full ledger history.
- `POST /pos-finance/supplier-entry/{store_id}/{id}` — a payment, bill or credit by hand; body under "Daily work routes". Not for a delivery that was stocked in with `supplier`: that bill is already posted.

**Supplier ↔ stock-in linkage (changed — this used to be a "not supported" caveat).**

`POST /inventory/stock-in` and `/inventory/bulk-stock-in` both accept a top-level **`supplier`** (optional ObjectId): one stock-in run is one delivery from one supplier. It is written to `Batch.supplier`, a real ref — `GET /inventory/batch/{store_id}?supplier=<id>` filters on it and populates the supplier's name, and the per-product inventory endpoint reports cost by supplier off it.

```json
{ "store_id": "…", "outlet_id": "…", "supplier": "<supplier _id>",
  "reference_number": "INV-4471", "items": [ … ] }
```

What to know:

- **`supplier_ref` is not a field on `Batch`.** Mongoose has always dropped it silently, so any recipe that wrote the supplier name into `reference_number` and called it a link was writing free text into a different field. Send `supplier`.
- **The bill is posted too** (it was not before): with `supplier`, the same transaction puts a PURCHASE of quantity × cost on their ledger and returns `supplier_entries`. `bulk-stock-in` posts one per chunk. Optional: `paid_amount` (+ `payment_method: 'CASH' | 'BANK'`, `bank_account`), which posts the PAYMENT as well (owner / manager). `client_request_id` (≤120) makes a repeat harmless.
- **Purchase return:** `POST /inventory/write-off` with `subtype: 'PURCHASE_RETURN'` and `supplier` posts the credit.

`reference_number` (max 320 chars) is still the right place for the **invoice / bill number**; it reaches the stock-movement log and is searchable there.

**How to attach a supplier to inventory:**

1. Search / create the supplier as above, capture `_id`.
2. Pass `supplier: "<_id>"` on every `stock-in` call of that delivery, with the bill number in `reference_number`.
3. Don't post the payable again: it is done. `supplier-entry` is for payments and for bills without stock.

## Cost price and batch cost (verified against `gigbig_backend@origin/dev` 2026-10-28)

Two costs on an advanced-inventory store:
- `products.cost_per_item` / `variants[].cost_per_item`: the **suggestion** for new stock.
- `batches.cost_price`: set once at stock-in, copied onto each sale. **Profit uses this one.**

Editing the product's cost never changes a batch. Background: until dashboard `c2ce4116` (20 Sep 2026), the stock-in form pre-filled the selling price as the batch cost.

### `POST /inventory/item-costs`

- **What it does:** suggests a stock-in cost, and lists an item's batches.
- **Auth:** inventory list access (`get_inv_list`).
- **Body:** `{store_id, items:[{product_id, variant_id?|null}] (max 500), include_batches?: boolean}`.
- **Response:** `{items:[{product_id, variant_id|null, price, product_cost, last_batch_cost|null, last_batch_at|null, suggested_cost|null, suggested_from:'last_batch'|'product'|null, batches?:[{_id, batch_no, outlet, outlet_name, cost_price, quantity, initial_quantity, sold, received_at, is_active}]}]}`.
  - `quantity` is units left (0 = sold out). `sold` is net units sold from the batch.
- **`suggested_cost` rule:**
  - the newest batch with 0 < cost < 97% of price;
  - else the product cost, when 0 < cost < price;
  - else `null`. **Never the selling price.**
- **Errors:** an unknown product or variant fails the **whole** call, so retry the items one by one.

### `POST /inventory/stock-in-check`

- **What it does:** warns about costs that look like typos. It is advisory only; nothing is blocked server-side.
- **Body:** `{store_id, items:[{product_id, variant_id?, cost_price}], accept_kinds?: string[]}`.
- **Response:** `{warnings:[{kind, product_name, variant_name, cost_price, price?, last_cost?, ratio?}]}`. The kinds:
  - `above_price`: cost > selling price;
  - `cost_jump` / `cost_drop`: cost ≥ 3× or ≤ ⅓ of the last batch;
  - `equals_price`: cost is 97–100% of the price. Returned **only** when `accept_kinds` includes `"equals_price"`; old app builds crash on unknown kinds.

### Batch cost correction (owner / manager only)

Correct a batch's cost after the fact. One transaction covers:
- the batch and its transfer copies;
- the ledger `unit_cost`;
- every sale's batch cost (restated on its own date);
- the movement logs;
- optional supplier debit/credit notes;
- an audit row.

The analytics days are marked for rebuild.

The routes:
- `POST /inventory/batch-cost/preview`
  - Body: `{store_id, batch_id, new_cost}`.
  - Response: old/new cost, units, sales restated (by month), stock value change, supplier notes proposed, and skipped orders (sold before batch costs were recorded).
- `POST /inventory/batch-cost/correct`
  - Body: `{store_id, batch_id, new_cost, reason (≥3 chars), expected_old_cost?, supplier_adjust (default false), client_request_id?}`.
  - A repeat with the same `client_request_id` is a no-op.
- `GET /inventory/batch-cost/history/{store_id}?batch_id=`
  - Earlier corrections.
- `POST /inventory/batch-cost/preview-many`
  - Body: `{store_id, batch_ids (max 200), new_cost}`.
  - Response: `{batches:[preview…], totals:{orders, cogs_change, stock_value_change}}`.
- `POST /inventory/batch-cost/correct-many`
  - Body: `{store_id, batch_ids, new_cost, reason, supplier_adjust, client_request_id (REQUIRED, 8–75 chars)}`.
  - Each batch is its own correction, with id `<client_request_id>:<batch_id>`.
  - Response: `{results:[{batch_id, success, correction?, repeated?, skipped?, reason?, error?}], totals:{orders, cogs_change, stock_value_change, corrected, skipped, failed}}`.
  - A batch already at `new_cost` comes back as `{success:true, skipped:true, reason:'same_cost'}`.

`scripts/fix_batch_costs.py` drives these for a whole store: dry run → CSV → `--apply`.

## Inventory adjustment (post-upload corrections)

There is no single "set quantity to X" endpoint — the ledger model uses batches. Pick the right verb:

| Goal | Endpoint | Notes |
|---|---|---|
| New stock arriving | `POST /inventory/stock-in` | Creates a new batch at its own cost price. Same payload as the initial upload flow. |
| Increase an existing batch (miscount) | `POST /inventory/adjust-batch` | `{store_id, outlet_id, batch_id, quantity, subtype: "COUNT_CORRECTION"\|"SYSTEM_FIX", reference_number?}`. Raises **that** batch in place, so a correction no longer invents a batch at a guessed cost. Role: `stock_in`. |
| Decrease / correct count | `POST /inventory/write-off` (subtype `COUNT_CORRECTION`) | Pulls from specific batches — you need `batch_id`. |
| Fix a batch's dates or bin | `POST /inventory/update-batch` | `{store_id, outlet_id, batch_id, mfg_date?, expiry_date?, bin_location?}` — `null` clears, omitted leaves alone. Never quantity, never `batch_code`. No ledger row. |
| Move between outlets | `POST /inventory/transfer-stock` | `{store_id, outlet_id, target_outlet, batches:[{batch_id, quantity}]}`. Role: `transfer_stock`. |

### Discovering `batch_id`

```
GET /inventory/batch/{store_id}?product={product_id}&outlet={outlet_id}&hasStock=true
```

Response: `{meta, items: [{_id (batch_id), product:{_id, name, ...}, batch_no, cost_price, outlet, quantity, initial_quantity, last_in_at, ...}]}`. For freshly-uploaded products there's typically one batch per outlet.

Alternate: `?group_id=<outletId>-<productId>-<variantId>` shortcut.

### Write-off (used for the "notebook says -1" correction)

```
POST /inventory/write-off
Authorization: Bearer <token>  + CF browser headers
Content-Type: application/json

{
  "store_id":  "<id>",
  "outlet_id": "<id>",
  "subtype":   "COUNT_CORRECTION",   // or DAMAGED | EXPIRED | LOST | THEFT | PURCHASE_RETURN | SYSTEM_FIX
  "reference_number": "bill notebook -1 correction",
  "batches": [ { "batch_id": "<id>", "quantity": 1 } ]
}
```

Response: `{"success": true}`. `user_id` is taken from the token, not the body. Role required: `write_off`.

### Transfer between outlets

**Scope**: same store only. Blanxer has no cross-store transfer endpoint — a store's inventory is siloed. This moves stock between two outlets that both belong to the same `store_id`.

```
POST /inventory/transfer-stock
Authorization: Bearer <token>  + CF browser headers
Content-Type: application/json

{
  "store_id":      "<store_id>",
  "outlet_id":     "<source_outlet_id>",
  "target_outlet": "<destination_outlet_id>",
  "reference_number": "",
  "batches": [ { "batch_id": "<id>", "quantity": 5 } ]   // qty ≥ 1, batch_ids must be unique in the array
  // or, instead of batches: "items": [ { "product": "<id>", "variant_id": null, "quantity": 5 } ]   (≤500; the server picks the batches, soonest expiry first)
}
```

Optional body fields: `note` (shown to the receiving outlet), `client_request_id` (safe retry).

Response: `{"success": true, "pending": false}`, or `{"success": true, "pending": true, "transfer": {"_id", "status": "PENDING"}}` when the receiving outlet has to accept it first (see "Transfers waiting for approval"). Role required: `transfer_stock`. Handler: `action-transfer-stock.ts` → `handleBatchTransfer.ts`.

**Internal behavior**: for each source batch (must be `is_active`, in the source outlet, belonging to the store), the server writes a `TRANSFER_OUT` log at the source and a matching `TRANSFER_IN` log at the target, then moves the quantity across `inventory_summary` atomically.

**Guards that will 400 / throw** — pre-check these before calling:

- `outlet_id === target_outlet` (source can't equal destination).
- Duplicate `batch_id`s in the `batches` array.
- Any `batch_id` not found, inactive, or not in the source outlet → server responds "Some source batches were not found".
- `quantity` less than 1, or greater than the batch's `current_stock`.

**Flow to build a transfer:**

1. `GET /inventory/outlets/{store_id}` → resolve source `outlet_id` and destination `target_outlet`.
2. `GET /inventory/batch/{store_id}?outlet={source_outlet}&product={id}&hasStock=true` → pick `batch_id`s that have enough stock.
3. `POST /inventory/transfer-stock` with the batches array.
4. Verify: `GET /inventory/list/{store_id}?outlet={target_outlet}&product_id={id}` should show the transferred quantity as `current_stock` at the destination; source's `current_stock` should have dropped by the same amount. With `pending: true` the units only show there after the transfer is accepted.

### Transfers waiting for approval

Only on stores with `inventory_transfer_approval` on (the owner's switch in Inventory → Settings; off by default): there **every** transfer waits. The units leave the source outlet at once and are at no outlet until someone decides. Accept / decline: the owner, or stock staff of the receiving outlet. Cancel: the sender, the owner, or a manager of the sending outlet. Accept and cancel take everything still waiting; if some items didn't arrive, decline those first, then accept the rest.

| Method | Path | What |
|---|---|---|
| GET | `/inventory/transfers/{store_id}?direction=incoming\|outgoing\|all&status=PENDING\|ACCEPTED\|DECLINED\|CANCELLED\|all&outlet=&page=&limit=` (≤100) | The list |
| GET | `/inventory/transfers/{store_id}/{id}` | One transfer with its lines |
| POST | `/inventory/transfers/{store_id}/{id}/accept` | The goods arrived: stock is added at the destination |
| POST | `/inventory/transfers/{store_id}/{id}/decline` | `{ reason, items?: [{product, variant_id?}] }`. `reason` is required. With `items` only those lines are declined and the rest keep waiting |
| POST | `/inventory/transfers/{store_id}/{id}/cancel` | `{ reason? }`. The sender takes it back |

Each POST answers `{ success, transfer, units, still_waiting }`. Units declined or cancelled go back to the source outlet.

### Image upload (before create)

`image_urls[]` on the create-product payload expects finished S3 URLs. There's no way to attach a raw file in the create call — upload each image first, collect the URLs, then include them in the create.

```
POST /product/{store_id}/file
Authorization: Bearer <token>  + CF browser headers
Content-Type: multipart/form-data

file:            <image binary>          (form field literally named "file")
upload_purpose:  product_image           (required; or "product_description" for rich-text images)
```

Response: `{"success": true, "file": {"file_url": "https://.../uploads/{store}/product_image-....jpg", "file_key": "...", "size": 12345, ...}}`. Handler: `product.controller.ts uploadFile`. Auth: owner / manager.

One call per image. **The first URL in `image_urls[]` becomes the primary/thumbnail** — order matters.

Optional field `source_hash` = sha-256 hex of the original photo (before cropping): the dashboard and MCP send it so the same photo is found again instead of re-uploaded.

**Already uploaded?** `GET /file/{store_id}/images?q=<file name part>&folder=<id|none>&page=&per_page=(≤60)&source_hash=<hex>` lists the store's images newest first (every plan and role; private files such as KYC documents and customer uploads are never listed). Reuse a hit's `file_url` instead of uploading again. Older backends answer it with an error.

**Never use `POST /product/{store_id}/{product_id}/file`**: it is the storefront's public route for customer uploads (no auth; saved as `public_upload`, hidden from Media, not attached to the product). To add a photo to an existing product, upload through `/product/{store_id}/file` and add the URL to its `image_urls` with the general-info edit.

**Server auto-converts raster images to WebP.** `fileUpload()` on the product routes is called without options (`product.routes.ts:83`) so `express-fileupload` applies no size cap, no `abortOnLimit`, and no MIME allowlist. The global `express.json()` / `urlencoded()` ~100 KB cap (`app.ts:29`) does NOT apply — multipart bypasses the JSON parser entirely. But `s3helper.ts s3Upload` (and its R2 mirror) rewrites the extension and pipes the body through `sharp(...).webp({ quality: 95 })` for any raster `image/*` mimetype:

| You upload | Stored as | Notes |
|---|---|---|
| JPG / PNG / HEIC / any raster `image/*` | **WebP quality 95** | Extension rewritten to `.webp`; `file_url` ends in `.webp`. |
| SVG (`image/svg…`) | SVG, as-is | Only image type left untouched. |
| Non-image (PDF, etc.) | Original mimetype, as-is | No conversion. |

**Practical rules for callers:**

- **Don't pre-convert format.** Send JPG/PNG straight from disk — the server converts to WebP for you. Trying to send WebP yourself just adds a round-trip.
- **Do downscale huge source images.** Files are buffered in memory + sharp reprocesses them; there's no code-level size cap but there's likely an upstream nginx / gateway limit and phone photos can hit it. If a batch will run into hundreds of MB, downscale to ~2000px on the long edge before upload.
- **Don't send corrupt / non-image bytes with an `image/*` mimetype.** `sharp` is the implicit validator — if it can't decode, `.webp()` throws and you get a `500`.
- **The `file_url` you save into `image_urls[]` will always be a `.webp` URL** for raster inputs. That's fine — the storefront and POS UI serve it directly.

**Fail-soft rule:** if one image fails to upload, still create the product with whatever URLs succeeded rather than aborting the whole product. Log the failure and let the user re-upload later through `/product/{store_id}/file`, then add the URL to the product's `image_urls`.

### Store settings — `GET /store/{store_id}`

```
GET /store/{store_id}
Authorization: Bearer <token>
```

Handler: `store.controller.ts getStoreDetails`. Returns the entire store document; payment-gateway secrets under `setting` are stripped for non-owners.

**Verified live response shape** (Example Store, 2026-07-20):

```jsonc
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "Example Store",
  "plan": "platinum",                     // top-level string — the plan-gate field
  "use_advanced_inventory": true,
  "customization": { "image_ratio": 2 },  // 1=1:1, 2=4:5 portrait, 3=9:16 portrait
  "setting": { /* payment secrets stripped for non-owners */ },
  ...
}
```

Confirmed: `.plan` is a top-level string, not nested. Empty/missing `plan` means the store has no paid subscription; any of the 5 paid codes means fully-premium.

Only image-related config lives at `customization.image_ratio`:

| Value | Aspect ratio |
|---|---|
| `1` | 1:1 (square) |
| `2` | 4:5 (portrait) |
| `3` | 9:16 (portrait) |

This is the **crop ratio for new uploads** — the dashboard's cropper uses it. The storefront never reads it: product cards show each photo at its own shape, so a photo uploaded uncropped makes its card a different size. There is no store-level dimension, size, or MIME setting; `image_ratio` is the entire image-related config surface. For uniform cards, pre-crop the source image to that ratio before uploading.

```
curl -s "https://api.blanxer.com/store/$STORE_ID" \
  -H "Authorization: Bearer $TOKEN" | jq '.customization.image_ratio'
```

### Full Web + POS upload flow (with images)

Web vs POS differ only in `channel` (Website `2`, POS `3`, All `1`); everything else — including the inventory step — is identical.

```
0. POST /api-key/check                     → {token, store._id}                (or reuse dashboard token)
1. GET  /store/{store_id}                  → read .plan, .use_advanced_inventory + .website_outlet, .customization.image_ratio
2. Detect mode: isAdvancedInventory = use_advanced_inventory === true && !!website_outlet
                (do NOT auto-run /inventory/enable — Platinum-only, one-way, requires outlet body)
3. [advanced only] GET /inventory/outlets/{store_id}  → pick outlet_id
── per product ──
4. POST /product/{store_id}/file           → upload each image, collect file_url[]
5. POST /product/{store_id}                → create with channel + image_urls, capture _id
6. [advanced inv] POST /inventory/stock-in { outlet_id, items:[{product_id, variant_id?, quantity, cost_price}] }
   [simple inv]    quantity from step 5 is already applied — no stock-in needed
── after batch ──
7. POST /order/print_request  +  GET /product/generate_barcode_quantity/...    → barcodes.pdf
8. GET  /inventory/list/{store_id}         → verify
```

**Web vs POS differences to remember:**

- `channel`: **Website = `2`**, **POS = `3`**, **All (both) = `1`**.
- **Images on Website**: `image_urls[]` is effectively mandatory — storefront cards show them, missing images look broken.
- **Images on POS-only**: optional — POS list works off name/barcode.
- Inventory model is identical either way — `use_advanced_inventory` decides whether `quantity` in the create body is applied directly (OFF) or forced to 0 with stock-in required (ON).

**Validation caps (server-side zod):**

| Field | Constraint |
|---|---|
| `name` | max 2000 chars |
| `price`, `compare_at_price`, `cost_per_item`, `weight` | ≥ 0 |
| Advanced-inventory `quantity` on create | forced to 0 regardless of what's sent |
| `stock-in.items[].quantity`, `write-off.batches[].quantity` | ≥ 1 |
| CF shielding on all POST/DELETE | browser headers or 403 `error code: 1010` |

### Deleting a product cleanly

**Backend from 2026-10-18:** `DELETE` (and `bulk_delete`) answer 409 `WRITE_OFF_STOCK` while stock remains; on the user's yes, `?confirm=WRITE_OFF_STOCK` (or `"confirm": ["WRITE_OFF_STOCK"]` in the bulk body) writes it off and deletes in one go. The manual recipe below works on both backends.

**Older backend:** `DELETE /product/{store_id}/{product_id}` (owner only, `product.service.ts:63`) only removes the Product document. It does **not** cascade to `Batch`, `StockLedger`, or `inventory_summary` — those become orphaned stock, still counted in totals dashboards and outlet on-hand until explicitly written off.

**Correct order: write-off first, then delete.**

**Step 1 — discover remaining batches for the product across all outlets:**

```
GET /inventory/batch/{store_id}?product={product_id}&hasStock=true&per_page=100
```

The batch collection is queried by `product` field, so this works whether the Product doc still exists or not. Each returned item has `_id` (the `batch_id`), `outlet`, and `quantity`. Group items by `outlet`.

If `meta.total === 0`, skip to Step 3.

**Step 2 — write off, one call per distinct outlet:**

```
POST /inventory/write-off
{
  "store_id":  "<store_id>",
  "outlet_id": "<outlet_id>",                            // ONE call per outlet
  "subtype":   "SYSTEM_FIX",                             // product-deletion cleanup (COUNT_CORRECTION also works)
  "reference_number": "Product deletion cleanup",
  "batches": [
    { "batch_id": "<batch_id>", "quantity": <remaining qty for that batch> }
  ]
}
```

Repeat for each outlet that had stock. Write-off requires `is_active: true` batches with `quantity >= requested`. Role required: `write_off`.

**Step 3 — delete the product:**

```
DELETE /product/{store_id}/{product_id}
```

Response: `{"success": true}`. Role required: `owner`.

**Why order matters:** if you delete first, the subsequent write-off's `Product.inventory_summary` update matches no document and silently no-ops, so the ledger records the deduction but the summary field stays stale. Write-off before delete keeps `quantity`, `inventory_summary`, and the stock ledger consistent — the delete is then a clean removal with zero orphaned stock.

**Role recap:**
- Delete a product: **owner only** (`validateStoreRole(..., ['owner'])`).
- Write off stock: **any user with `write_off` inventory role** (owner/manager/csr with the role granted).
- A store manager can therefore clean up stock but can't delete the product itself.

### Barcode PDF generation (post-upload label printing)

Barcodes are auto-assigned on `POST /product/{store_id}` — the product doc's `barcode` field is set at creation time (base 100 + product number for the base product, plus per-variant barcodes). There's no separate "generate barcode" step for the codes themselves. What you're generating in this flow is the **printable label PDF** — one page per physical unit.

The flow reuses Blanxer's order-label print-request machinery with `print_for: 2` (barcodes) instead of `1` (shipping labels).

**Step 1 — create a print request:**

```
POST /order/print_request/{store_id}
Authorization: Bearer <token>  + CF browser headers
Content-Type: application/json

{
  "orders": ["<product_id>", "<product_id>", ...],   // ⚠ misnomer: these are PRODUCT ids, not order ids
  "print_for": 2                                      // 2 = barcodes, 1 = shipping labels
}
```

Response: `{"success": true, "id": "<print_id>"}`. Handler: `print-request.ts`. Any authenticated store user.

**Step 2 — download the PDF:**

```
GET /product/generate_barcode_quantity/{store_id}/{print_id}
    ?token=<JWT>
    &quantities=<url-encoded JSON>
    &show_name=true&show_price=true&show_barcode=true
```

Streams `application/pdf` with `Content-Disposition: inline; filename="barcodes.pdf"`. **Save the response body straight to a `.pdf` file** — the CLI just needs to write bytes.

- **`token` goes in the query string, not the header.** The UI opens this in a new tab, so `authRoleCheck()` reads the JWT from the query. This is why it works as a plain download URL.
- **`quantities`** is a URL-encoded JSON map: `{ "<productId or variantId>": <label count> }`. If omitted, falls back to each product's stored `quantity`.
- **Key semantics**: use `variant._id` for variant products; use `product._id` for simple (non-variant) products. Mixing them will drop labels.
- Backend validates `print_for === 2` and that the print-request's store matches — mismatch throws.

Sibling endpoint `GET /product/generate_barcode/{store_id}/{print_id}` (no `quantities`) prints one label per unit of the product's stored `quantity` — simpler but less precise. For the upload flow, use `_quantity` since you know exactly how many you stocked in (and can subtract for any post-upload write-offs).

**Label option query flags** (from `barcodeSchema`): all boolean — `show_name`, `show_variant`, `show_price`, `show_barcode`, `show_store`, `show_crossed_price`, `crossed_as_mrp`, `show_company_info`, `use_alt_barcode`, `prefix_barcode`, plus style switches `jewelry_tag`, `jewelry_tag_90`, `jewelry_cutout`, `mrp_label`, `mrp_center`.

- `crossed_as_mrp` — print the compare-at price **alone**, labelled MRP, instead of the selling price. Different from `show_crossed_price`, which prints both.
- `use_alt_barcode` — print the product's own `alt_barcode` instead of the generated one, falling back to the generated one when alt is empty.
- `prefix_barcode` — prepend `BARCODE_PREFIX` to the generated barcode **at print time only** (never to `alt_barcode`); the stored barcode is unchanged and the prefix is stripped on scan. For scanners that choke on short codes.
- **Label shape is decided by one winner, in this order:** `mrp_label` → `jewelry_cutout` → `jewelry_tag_90` → `jewelry_tag` → the default label. Each sets its own page size, so passing two only applies the first in that list.

**⚠ Title-line logic on the default 50×25mm label (barcode-utils.ts:143-155)** — the top line of the label is chosen by an `if / else-if`, so `show_store` wins over `show_name`:

```js
if      (options.flags.show_store) → storeName.toUpperCase()
else if (options.flags.show_name)  → productName.toUpperCase()
```

**Defaults are not what you'd guess.** Every flag in `barcodeSchema` uses `booleanField`, which has `.default(true)` (barcode-utils.ts:18-29). So **omitting `show_store` does NOT mean false — it defaults to `true` and the title becomes the store name**, regardless of what `show_name` is set to. The only flags that default to `false` are `show_crossed_price`, `jewelry_*`, `mrp_*`, `show_company_info`.

**Rule: to get the product name as the title, you must send `&show_name=true&show_store=false` explicitly.** Full working GET:

```
GET /product/generate_barcode/{store_id}/{print_id}
    ?token=<JWT>&show_name=true&show_store=false&show_price=true&show_barcode=true
```

**Layout variants where the logic differs:**

- **Jewelry tag / jewelry cutout** (barcode-utils.ts:259-273, 359-373) — NOT `else-if`; both lines print. Store on line 1, product name on line 2. `show_store=false` still gets product name to the top.
- **MRP label** (barcode-utils.ts:445-453) — only `show_name` matters for the title; prints `Product - Variant`. Store name only appears in the small "Imported & distributed by" block at the bottom.

**Cross-reference in Blanxer's own clients**: the dashboard label modal defaults `show_store: false` and force-clears `show_name` when the user ticks "store". Following the same convention in this skill keeps behavior identical to the UI.

**⚠ Cloudflare on the PDF GET**: contrary to the assumption that only mutating requests need browser headers, `GET /product/generate_barcode_quantity/...` also returns `403` from Cloudflare without `User-Agent` + `Origin` + `Referer` (confirmed 2026-07-20). Always send the browser headers on this GET too. The POST print-request definitely needs them (it's a POST).

**Note on the barcode value itself (no separate endpoint)** — the scannable code on each label is assigned at product creation, not generated separately:
- `productNumber = 100 + store.product_count` (atomic `$inc` in utils.ts:169; see add-product.ts:115-116).
- Base product → `barcode: productNumber`; variants → `${productNumber}${getVariantNumber(i+1)}` (3-digit padded, e.g. `104001`).
- Bulk path does the same at bulk-product-add.ts:296-303.
- Rendered as Code128 via bwip-js (barcode-utils.ts:114). No "regenerate barcode value" API exists.

**Post-upload recipe (recommended for the automated flow):**

1. Collect `product_id`s from the upload loop.
2. Fetch authoritative `current_stock` per product via `GET /inventory/list/{store_id}?outlet={outlet_id}&per_page=100` — this reflects any post-upload write-offs.
3. Build `quantities` map: `{product_id: current_stock}`. For variant products, key by `variant._id` instead.
4. `POST /order/print_request/{store_id}` with `orders: [pids]` + `print_for: 2` → get `print_id`.
5. `GET /product/generate_barcode_quantity/{store_id}/{print_id}` (query string: `token`, url-encoded `quantities`, label flags) with CF browser headers → save PDF.
6. Copy PDF next to the source CSV or into the source folder (e.g. `<DDMMM Entry>/barcodes.pdf`) so the user can find it.

### Reprinting barcodes on demand ("download later")

**Print requests are reusable and unrelated to the upload session** — you can generate a fresh one for any existing products at any time. The barcode value on each label is the product's persistent `barcode` field (set at creation), so reprints months later produce the same scannable code.

Two modes are exposed on the product page — both are the same two-step flow, differing only in the download endpoint:

| Mode | Endpoint | Copies per item |
|---|---|---|
| **Simple** — one label per current stock unit | `GET /product/generate_barcode/{store_id}/{print_id}` | Reads product's live `quantity` (or variant.`quantity`). No `quantities` param needed. |
| **By quantity** — caller picks count | `GET /product/generate_barcode_quantity/{store_id}/{print_id}` | From URL-encoded `quantities` JSON. Falls back to stored qty if omitted. |

Both accept `?token=<JWT>` + the same label flags. Both need CF browser headers.

**Step 0 — discover product IDs** (skip if you already have them from an earlier upload or from context):

- `GET /product/pos/{store_id}` — POS product listing. Use for searching by name.
- `GET /product/{store_id}/{product_id}` — fetch a single product (returns `barcode` + `variants[].barcode` too).

**Steps 1 & 2 — identical to the post-upload flow:**

```
POST /order/print_request/{store_id}
{ "orders": ["<product_id>", ...], "print_for": 2 }
→ { "success": true, "id": "<print_id>" }
```

Then either:

```
# Simple mode (reprint from product page default — reads stored qty)
GET /product/generate_barcode/{store_id}/{print_id}
    ?token=<JWT>&show_name=true&show_price=true&show_barcode=true

# By-quantity mode (caller picks per-product count)
GET /product/generate_barcode_quantity/{store_id}/{print_id}
    ?token=<JWT>
    &quantities=<url-encoded {"<pid_or_vid>": <count>, ...}>
    &show_name=true&show_barcode=true
```

**When to pick which:**
- **Simple** = natural default for a UI-style "reprint labels for this product" ask ("print labels for `3. 12/7 sall set`"). Zero bookkeeping — it just uses live stock.
- **By-quantity** = you want a specific count regardless of stock ("give me 3 spare labels for damaged tags", "print 10 of everything for a booth").

**Variant products:** for `quantities` map, key by `variant._id`; simple mode automatically uses each variant's stored `quantity`.

### Read-back / verify

```
GET /inventory/list/{store_id}?outlet={outlet_id}&product_id={id}&page=1&per_page=15
```

Response: `{meta, items: [{_id:{product,variant,outlet}, product_name, sku, current_stock, cost_price, selling_price, batch_count, stock_status}]}`. `outlet` and `product_id` are optional filters. Role: `get_inv_list`.

Summary cards (totals, low/dead/expiring counts):

```
GET /inventory/summary/{store_id}?outlet={outlet_id}   # &fresh=1 bypasses 1h cache
```

Movement history: `GET /inventory/stock-movement-logs/{store_id}` and `.../stock-movement-detail/{store_id}/{sm_id}`.

### "Adjust to target quantity" recipe

1. `GET /inventory/list/{store_id}?outlet=...&product_id=...` → read `current_stock`.
2. Compute delta = target − current.
3. If delta > 0 → `POST /inventory/stock-in` with `quantity: delta`.
4. If delta < 0 → `GET /inventory/batch/...&hasStock=true` to get `batch_id`, then `POST /inventory/write-off` with `subtype: "COUNT_CORRECTION"` and `quantity: |delta|`.
5. Re-check via `/inventory/list` or `/inventory/summary?fresh=1`.

## Channel mapping observation

The UI dropdown shows `All / Website / POS` and the internal codes from a live capture were `1 / 2 / 3` respectively (confirmed for POS = 3 by submitting with that selection and seeing `"channel":3` in the body).

## Orders (mount `/order`)

Feature dir: `features/order/`. Handles storefront checkout, admin/POS create, edit-items, status updates, courier submits, labels, reviews, exports. Routes: `features/order/routes.ts`. Handlers: `features/order/task/*` (re-exported via `task/index.ts`).

Auth conventions: `authRoleCheck()` with no args = any authenticated store user; `authRoleCheck('owner','manager','csr')` = restricted. `authFromApiKey()` = api-key path (used by Sambad marketplace). Public routes have no middleware.

**Complete route table (41 routes):**

| # | Method | Path | Auth | Handler |
|---|---|---|---|---|
| 1 | GET | `/get_tracking_link/:order_id` | public | getTrackingLinkFromOrder |
| 2 | GET | `/public/:store_id/id/:order_id` | public | publicGetOrderDetails |
| 3 | POST | `/public/submit-review` | public | publicReview |
| 4 | POST | `/public/cancel` | public | publicCancelOrder |
| 5 | POST | `/:store_id([0-9a-f]{24})` | public + orderLimiter | createOrder (storefront) |
| 6 | GET | `/delivery_address_for_upaye/:store_id` | any auth | getAddressForUpaye |
| 7 | GET | `/pick-and-drop-branches/:store_id` | any auth | getPickAndDropBranches |
| 8 | GET | `/pick-and-drop-addresses/:store_id` | any auth | getPickAndDropAddresses |
| 9 | GET | `/:store_id/export_order` | owner, manager | exportOrderToExcel |
| 10 | GET | `/:store_id/export_order/v2` | owner, manager | exportOrderToExcelV2 |
| 11 | GET | `/:store_id/reviews` | owner, manager, csr | getStoreReviews |
| 12 | GET | `/sales_overview/:store_id/:product_id` | owner, manager | salesOverview |
| 13 | GET | `/print_request/:store_id/:print_id` | any auth | getOrderFromPrintRequest |
| 14 | GET | `/:store_id` | any auth | getStoreOrders |
| 15 | GET | `/dispatched/:store_id` | any auth | getDispatchedOrders |
| 16 | GET | `/:store_id/:order_id` | any auth | getOrderDetails |
| 17 | POST | `/:store_id([0-9a-f]{24})` | public + orderLimiter | ⚠ DUPLICATE of #5 |
| 18 | POST | `/sambad/create` | `authFromApiKey()` | sambadCreateOrder |
| 19 | POST | `/create/:store_id` | owner, manager, csr | adminCreateOrder |
| 20 | POST | `/create-lead/:store_id` | owner, manager, csr | adminCreateLead |
| 21 | POST | `/create-via-pos/:store_id` | owner, manager, csr | posCreateOrder |
| 22 | POST | `/pos-check-qr-status/:store_id` | owner, manager, csr | posCheckQrPayment |
| 23 | POST | `/create_label/:store_id` | owner, manager, csr | createLabel |
| 24 | POST | `/update_label/:store_id/:order_id` | owner, manager, csr | updateOrderLabel |
| 25 | POST | `/change_order/:store_id/:order_id` | owner, manager, csr | changeOrderItems |
| 26 | POST | `/print_request/:store_id` | any auth | printRequest |
| 27 | POST | `/:store_id/:order_id/aramex` | owner, manager, csr | submitToAramex |
| 28 | POST | `/:store_id/:order_id/ncm` | owner, manager, csr | submitToNcm |
| 29 | POST | `/:store_id/:order_id/dash` | owner, manager, csr | submitToDash |
| 30 | POST | `/:store_id/:order_id/pathao` | owner, manager, csr | submitToPathao |
| 31 | POST | `/:store_id/:order_id/upaya` | owner, manager, csr | submitToUpaye |
| 32 | POST | `/:store_id/:order_id/fabbud` | owner, manager, csr | submitToFabbud |
| 33 | POST | `/:store_id/:order_id/pick-and-drop` | owner, manager, csr | submitToPickAndDrop |
| 34 | POST | `/:store_id/:order_id/daraz` | owner, manager, csr | submitToDaraz |
| 35 | DELETE | `/:store_id/:order_id` | owner, manager, csr | deleteOrder |
| 36 | POST | `/:store_id/delete_bulk` | owner, manager | deleteOrderBulk |
| 37 | POST | `/:store_id/:order_id/status` | owner, manager, csr | updateStatus |
| 38 | POST | `/:store_id/bulk_status` | owner, manager, csr | updateStatusBulk |
| 39 | POST | `/:store_id/:order_id/customer` | owner, manager, csr | updateCustomerDetails |
| 40 | DELETE | `/label/:store_id/:label_id` | owner, manager | deleteLabel |
| 41 | DELETE | `/:store_id/:order_id` | owner, manager, csr | ⚠ DUPLICATE of #35 |

**Rate limiter (`orderLimiter`)**: 5 requests / 10 min, keyed by `${store_id}_${ip}`. Applied only to the public `createOrder` (routes 5 & 17).

**Duplicate registrations**: `POST /:store_id` (routes 5 & 17) and `DELETE /:store_id/:order_id` (routes 35 & 41) are each registered twice. The first registration wins in Express — the second is dead code.

### Admin create — `POST /order/create/:store_id`

```json
{
  "customer_id": "<mongo_id>",
  "products": [
    { "product": "<product_id>", "variant": "<variant_id>", "quantity": 2 },
    { "product": "", "name": "Gift wrap", "price": 150, "cost_price": 50, "quantity": 1 }
  ],
  "customer_full_name": "Ram",
  "customer_address_city": "Kathmandu",
  "customer_address": "Main Branch",
  "customer_address_landmark": "",
  "order_note": "",
  "override_delivery_charge": -1,
  "discount": 0,
  "payment_status": "Paid",
  "payment_method": "cash",
  "partial_payment_amount": 0,
  "force": false,
  "code": "",                // Offers stores: a discount code (quote it first), see "Offers"
  "removed_offers": [],      // Offers stores: automatic offers to leave off
  "gift_choices": {}         // Offers stores: { <offer id>: "productId|variantId" }
}
→ { "status": "success", "_id", "order_number" }
   // or { "status": "halt", ... } if same-phone order exists within 7 days and force=false
```

**Variants (2026-10-18):** a line for a product with variants must name one (`variant`). A product with exactly one variant uses it; with several, the call fails with `Pick an option for "X": S, M`: ask the user which, never pick for them. A product without variants ignores a stray id. Quantities are whole numbers. The same applies to `/create-lead`, Sambad orders, edit items, the POS sale routes and exchange items.

### POS sale — `POST /order/create-via-pos/:store_id`

```json
{
  "outlet": "<outlet_id>",
  "customer_id": "",
  "products": [ { "product": "", "name": "Loose item", "price": 200, "quantity": 1 } ],
  "discount": 0,
  "payment_method": "split",
  "cash_amount": 200,
  "qr_amount": 300,
  "pan": "", "company_name": ""
}
→ { success, order:{…}, customer, cashier,
    store:{name,address,phone_number,receipt_footer},
    qr_data: { prn, socket_url, qr_payload, amount } | null }
```

- `outlet` is required when advanced inventory is ON.
- `split` requires both `cash_amount>0` and `qr_amount>0`, and `cash+qr == total-discount`.
- `qr` / `split` trigger Fonepay dynamic QR — poll `POST /order/pos-check-qr-status/:store_id`.
- POS orders are created with `status: "Completed"`, `channel: 3` (POS).
- Offers stores: also `code`, `removed_offers`, `gift_choices`; offers apply before the cashier `discount`, so size `cash_amount` / `qr_amount` to the quoted total (see "Offers").

### ⚠ Custom (non-catalog) line items

There is **no `is_custom` flag**. A line is "custom" purely when `product` is empty and you supply `name` + `price` (+ `cost_price` where accepted). Stored as `{product_name, price, quantity}` with no `product_id`.

| Endpoint | Custom items? |
|---|---|
| Admin create `/create` | ✅ |
| Lead create `/create-lead` | ✅ |
| POS create `/create-via-pos` | ✅ |
| Change items `/change_order` | ✅ |
| Public checkout `POST /:store_id` | ❌ — every line must reference a real catalog product id |

### Edit line items — `POST /order/change_order/:store_id/:order_id`

```json
{
  "products": [
    { "product": "<id>", "quantity": 3 },
    { "product": "", "name": "X", "price": 100, "quantity": 1 }
  ],
  "partial_payment_amount": -1,
  "discount": -1,
  "delivery_charge": -1
}
→ { "success": true }
```

Sentinel values: `-1` = keep current, `0` = clear (partial → `Unpaid`), `>0` = set (partial → `Partial`). `discount: -1` ignored if the order came from a coupon. On an order priced by Offers, send the lines as the order shows them (gift / free units included); the server re-prices with the order's saved offers, and `discount` is the staff's extra on top.

Editable only when `status ∈ {Draft, Pending, Processing}` and `payment_status != "Paid"`. The single-order GET returns a `can_edit_items` boolean telling you this upfront.

### Update status / payment — `POST /order/:store_id/:order_id/status`

```json
{
  "status": "Dispatched",
  "payment_status": "Paid",
  "payment_method": "cash"
}
→ { "success": true }
```

- `status` and `payment_status` are both required.
- `payment_method` is **rejected if a gateway Transaction already exists** for the order (you can't overwrite gateway records).
- Moving into `Cancelled`/`Returned` restores inventory; moving out re-reduces it.
- `Dispatched`/`Delivered` also set `dispatched_at`/`delivered_at`, fire SMS + delivered email.
- Multi-outlet release: optional `group_scope: 'order'|'group'` cancels one parcel or every parcel of a split checkout (see "Pooled stock").

### Enums (order-level, stored as strings)

**Order status**: `Inactive` (unpaid online / lead), `Draft`, `Pending`, `Processing`, `Waiting Pickup`, `Dispatched`, `Delivered`, `Cancelled`, `Returned`, `Completed` (POS only).

**payment_status**: `Paid`, `Unpaid`, `Partial`, `Pending`, `Processing`, `Failed`, `Refunded`.

**payment_method** (string on the order):

| Value | Meaning | | Value | Meaning |
|---|---|---|---|---|
| `COD` | Cash on delivery || `khalti` | Khalti wallet |
| `cash` | Cash (POS/manual) || `connectips` | ConnectIPS |
| `qr` | Fonepay dynamic QR || `bank_deposit` | Manual bank deposit |
| `fonepay` | Fonepay || `card` | Card |
| `esewa` | eSewa || `nps` | Nepal Payment Solution |
| `nabil_card` | Nabil card || `split` | POS cash+QR (POS only) |
| `Manual` | auto-set when `Paid` w/ no method |||||

**channel** (numeric): `1` Manual · `2` Web (default) · `3` POS · `4` Sambad · `5` Marketplace.
**logistics** (numeric): `0` None · `1` Aramex · `2` Pathao · `3` NCM · `4` Dash · `5` Upaya · `6` Fabbud · `7` Pick&Drop · `8` Daraz.

**`ordered_products` subdoc**: `product_id?` (absent for custom), `product_name`, `price`, `compare_at_price`, `cost_per_item`, `customization_charge`, `variant_id`, `variant_name`, `quantity`, `remained_quantity`, `sku`, `discount_amount`, `custom_fields[]`, `categories[]`.

**Order-level discount**: `{discount_id, code, d_value, d_type(1 FLAT | 2 PERCENT | 3 SHIPPING), claim?}`. `claim` (`claimed` | `released`) marks whether a storefront coupon's use is held by this order. Offers orders add `promotions[]`, `promo_total`, `delivery_charge_before_promo` and per-line `promo_discount` / `promo_allocations` / `free_qty` (see "Offers").

**Partial-payment integrity rule** (all endpoints): `discount + partial_payment_amount ≤ product_total (+ delivery_charge in change_order)`.

### List / read

```
GET /order/:store_id?from=<ISO>&to=<ISO>&status=<exact>&query=<text>&label=<label>
→ { orders: [ {…projected fields…, cod_amount} ], labels: [...] }
```

`query` (full-text search) overrides the date range. Empty `status` excludes `Inactive`.

Multi-outlet release (paged mode): `split`, `checkout_group`, `outlet`, `to_pack` filters, and `checkout_group` / `linked_orders` on the detail (see "Pooled stock").

**Paged mode (added 2026-10, `get-store-orders.ts`).** Send `page` and the handler switches to a paged query; omit it and the response is byte-for-byte the legacy full list, so nothing existing breaks.

```
GET /order/:store_id?page=1&per_page=30&status=&label=&channel=pos|online&printed=printed|not_printed
→ { orders: [...], labels: [...], meta: { page, per_page, has_more } }
```

- `per_page` defaults to 30, max 100. Sorted `created_at: -1, _id: -1`.
- `channel` and `printed` are **only honoured on the paged path** — they're ignored without `page`.
  `channel=pos` → `channel == 3`; `channel=online` → `channel != 3`. `printed` tests `printed_at`.
- `meta.has_more` comes from reading one extra row, not a count — so there is no `total`. Page until `has_more` is false.
- Use it for anything iterating a busy store: measured on a real store's 90 days, page 1 was 31 KB / 88 ms against 482 KB / 256 ms for the unpaged list.

```
GET /order/:store_id/:order_id
→ full order + comments + stock_movements + can_edit_items + integration flags (hasAramex/…)
```

### Returns & exchanges (online orders)

POS sales have their own `/pos/sale/:store_id/:id/return`; these are for website, manual and app orders.

```
GET  /order/:store_id/:order_id/returnable       owner|manager|csr — what is still eligible, per `line`
GET  /order/:store_id/:order_id/returns          owner|manager|csr — returns already recorded
POST /order/:store_id/:order_id/return-preview   owner|manager|csr — the server's numbers; same items, writes nothing
POST /order/:store_id/:order_id/return           owner|manager     — record one
POST /order/:store_id/:order_id/return-damaged   staff with the return right — { items: [{ …, quantity }] }: returned goods that can't be sold
```

```jsonc
{
  "type": "REFUND",                 // REFUND | EXCHANGE
  "items": [                        // ≥1
    { "line": 0,                    // from /returnable; tells two lines of one product apart
      "product_id": "…", "variant_id": "…", "product_name": "…",
      "quantity": 1,
      "reason": "DAMAGED" }         // 'DAMAGED' is never restocked; anything else is free text
  ],
  "exchange_items": [               // EXCHANGE only; the server prices catalogue items
    { "product_id": "…", "variant_id": "…", "quantity": 1 }
  ],
  "refund_amount": 0,               // optional, at most the preview's max_refund
  "collect_amount": 0,              // optional: what to collect when the replacement costs more
  "paid_from": { "account": "…" },  // or { "shift_id": "…" } | { "store_credit": true } | { "outside": true } | {}
  "restock": true,                  // default false
  "notes": "",
  "client_request_id": "…"          // a repeat with the same id is one return
}
```

- **Don't send prices** for returned or catalogue items: the server uses the order's own line and ignores yours.
- **Ask where the refund was paid from.** `{}` = "not known yet": it waits in Finance → Reconcile. Leaving `paid_from` out lets the server guess, so always send it when money goes back.
- An exchange makes a new order for the replacement.

### Export

- `GET /order/:store_id/export_order` — owner/manager, one row per order.
- `GET /order/:store_id/export_order/v2` — one row **per line item**, for orders with several products.

### Public storefront checkout — `POST /:store_id` (createOrder)

File: `task/create-order.ts`. Path: `POST /:store_id` (Mongo-id-shaped path). Public + `orderLimiter` (5/10min per `store_id_ip`). Body is merged with params + server-injected `ip`/`user_agent`; `customer_email` is pre-cleaned.

**Zod schema** (distinct from the admin/POS create bodies):

```
store_id: valid MongoId (from param)
products: array (min 1) of {
  product: string, default ''         // catalog product _id — REQUIRED for real lines
  variant: string, default ''         // variant _id
  quantity: number, min 1, default 1
  customization_charge: number, min 0, default 0
  custom_fields: any, optional
}
sender_full_name / sender_email / sender_phone_number / delivery_date / pan / company_name  (all optional or defaulted)
customer_full_name: string, min 2, max 120                (REQUIRED)
customer_email: optional email
customer_phone_number: string, length EXACTLY 10          (REQUIRED)
customer_address_city: string, min 2, max 320             (REQUIRED)
customer_address: string, min 2, max 320                  (REQUIRED)
customer_address_landmark: string, max 320, default ''
order_note: string, max 320, default ''
coupon: string, default ''         // only while Blanxer has offers off: the coupon _id; read only if length > 20 (a 24-hex id, else looked up as a code)
code: string ≤40, default ''       // stores with Offers: the typed code (any case); one per order
removed_offers: string[] ≤20       // stores with Offers
gift_choices: { [offerId]: 'productId|variantId' }   // stores with Offers
url: string, default ''
paymentMethod: string, default 'COD'   // free string, not enum — only 'COD' is special-cased
ip / user_agent: server-injected
```

**Key behavior:**

- **No custom line items** — every entry MUST reference a real catalog product. Empty `product` values are filtered out; if none remain → `"Product is required"`. Variant required if the product has variants. Out-of-stock rejected unless `continue_selling`.
- `paymentMethod` is a **free string**; only `'COD'` is special-cased. If `paymentMethod == 'COD'` and the delivery location has COD disabled → rejected.
- **Status set to `'Pending'`** if `paymentMethod == 'COD'`, else `'Inactive'`. COD orders immediately reduce inventory; non-COD wait for payment.
- **Silent no-op success for spam**: emails containing `mailinator.net` or phone `0000000000` return the shape below with `_id: ''` and no order created. The code / coupon isn't checked on this path.
- **Coupons (only used while Blanxer has offers off), since backend #325:** codes are trimmed and upper-cased (not case-sensitive); `POST /public/coupon` holds nothing and is rate-limited to 40 / 10 min / IP; the use is claimed inside the order's transaction (the loser of a last-use race gets `This coupon has just been used up`) and given back on cancel, failed payment or an expired unpaid checkout; retention SMS codes are bound to the order's phone (another phone: `Coupon code not available`).
- **Offers stores:** the order is priced by the offers engine; a rejected `code` fails with HTTP 401 `{"fields":{"code": "<message>"}}` and the response adds `offers {applications, code, totals}`. Never send gift lines (`added_by` in a quote) as products.

**Response:**

```json
{ "success": true, "_id", "order_number", "total_price", "total_quantity", "delivery_charge", "email", "slug": "" }
```

### Store pickup (rules in the backend's `docs/fulfilment-rules.md`)

Platinum stores on advanced inventory with 2+ active outlets can let website shoppers collect an order at an outlet (Setting → Checkout → Store pickup & fulfilment).

- **Storefront:** `check_domain` carries `store_pickup {outlets: [{_id, name, address, contact_number}], pay_at_store, advance}` (absent / empty = no pickup). The checkout sends `fulfilment: 'pickup'` + `pickup_outlet: <outlet _id>` on `POST /order/:store_id` and on the quote; `POST /order/public/pickup-stock` `{store_id, lines}` → per-outlet stock + a recommended outlet. No delivery charge; the address is still required. `paymentMethod: 'COD'` = **pay at the store** (refused when the store turned pay-at-store off; with a pickup advance it pays part online first like any advance order).
- **The order:** `fulfilment {type: 'pickup', outlet, outlet_name}`, `order.outlet` = that outlet. Its stock comes from that outlet, and reports keep it a website (Online) sale under that outlet.
- **Courier submits** on a pickup answer `409 needs_confirmation {code: 'PICKUP_ORDER'}`; resend with `confirm: ['PICKUP_ORDER']` only after the user says yes.
- **Move the fulfilling outlet:** `POST /order/:store_id/:order_id/fulfil-from` `{outlet}` (staff; only before it is sent, not a counter sale, no courier booking). Stock moves with it.
- Setting: `GET/POST /store/:store_id/checkout/fulfilment` (owner/manager) — `{pickup_enabled, pickup_outlets, choose_outlet, pickup_pay_at_store, pickup_advance {enabled, basis: fixed|percent, amount, percent}}`.

### Pooled stock: selling online from several outlets (multi-outlet release)

Contract: `plans/multi-outlet/api-contract.md`. A store is **pooled** when `store.checkout.fulfilment.online_stock === 'pooled'` and it is still eligible. **Every new path checks that first; on any other store the old code runs and the output is identical.** New body fields and query params are optional; new response fields are additive.

**Eligibility** (all of): Blanxer super admin allowed it (`store.limits.pooled_allowed`), Platinum + advanced inventory with a website outlet (same as store pickup), and at least 2 pool outlets with `ships_online` (active, a `city`, and a courier binding / `courier_pickup`, or no courier plugin at all = own delivery). An outlet that can't ship can stay in the pool: it is skipped for delivery and still counts for pickup.

**Setting** — `GET /store/:store_id/checkout/fulfilment` (staff) / `POST` (owner, manager). The payload gains:

```jsonc
"fulfilment": { /* pickup fields */, "online_stock": "pooled", "pool_outlets": ["65a…01","65a…02"],
                "website_display": { "stock": "combined", "show_stores": false } },
"pool": { "allowed": true, "eligible": true, "blockers": [], "warnings": ["Map Butwal to a Tigg location …"],
          "outlet_checks": [ { "_id": "…", "name": "Butwal", "city": "Butwal", "online_buffer": 1, "active": true,
                               "in_pool": true, "ships_online": true, "problems": [] } ] },
"limits": { "outlet_limit": 12, "outlet_count": 9 }
```

- POST body = today's plus any of `online_stock`, `pool_outlets` (ordered; the order is the routing tie-break), `website_display`. **A field left out keeps its saved value** (the endpoint now merges).
- Refusals, 400 `{ message, error_code }`: `POOL_NOT_ALLOWED` (support hasn't allowed it), `POOL_BLOCKED` (message = the blockers), `DISPLAY_NEEDS_POOL` (`stock: 'combined'` while not pooled). Turning pooled off always works and resets the display to `website_outlet`.
- This is the owner's dashboard setting (Setting → Checkout → Store pickup & fulfilment). Don't switch pooled on or off, or change the pool, without the user's explicit yes.

**Outlet fields** (`POST /inventory/update-outlet`): `city` (a store delivery place; 400 `OUTLET_CITY_INVALID` otherwise), `online_buffer` (units never offered online, default 0), `courier_bindings: [{ courier: 'pathao'|'ncm'|'pickndrop'|'hello', account: 'default', pickup_ref, is_default }]` (whole array replaced; a pathao / ncm binding also writes `courier_pickup`). `GET /inventory/outlets/:store_id` returns them.

**Delivery charge per outlet** (read: staff; write: owner/manager, and only with `pooled_allowed` + Platinum + advanced, else 403 `POOL_NOT_ALLOWED`). `outlet.delivery_charge = { mode: 'store'|'store_plus'|'own'|'free', adjust?: { basis: 'amount'|'percent', value }, overrides?: { defaults: (number|null)[6], places: { [place]: (number|null)[6] } } }`. `store_plus` = store charge + amount or percent (never below 0); `own` = cells on top of the store's matrix (`null` = the store's cell, `-1` = this outlet's default); `free` = 0. COD per place stays store-wide. While the store isn't pooled, saved outlet rates are ignored.

| Method & path | Body | Response |
|---|---|---|
| `GET /store/:store_id/outlet/:outlet_id/delivery-charge` | — | `{ outlet, delivery_charge, store_table, effective: {defaults, places}, changed_cells, changed_places, label }` |
| `PUT /store/:store_id/outlet/:outlet_id/delivery-charge` | `{ mode, adjust?, overrides? }` (unknown place → 400 `UNKNOWN_PLACE`) | same as GET |
| `GET /store/:store_id/outlet-delivery` | — | `{ outlets: [{ _id, name, in_pool, mode, label, changed_cells, changed_places }] }` |
| `POST /store/:store_id/outlet-delivery/copy` | `{ from: 'store' \| outletId, to: outletId[] (1..50), replace }` | `{ updated: outletId[] }`; with `replace: false` and a target that has its own setup: 409 `needs_confirmation { code: 'REPLACE_OUTLET_RATES' }` (resend `replace: true` after the user's yes) |
| `GET /store/:store_id/outlet-delivery/compare?band=0..5` | — | `{ band, outlets, rows: [{ place, store, charges: {[outletId]: n}, differs }] }` |

Labels: "Same as store", "Store +Rs 50", "Store +20%", "Own rates · 12 cities changed", "Free".

**Routing** (which outlet ships to a place): `GET /store/:store_id/fulfilment/routing` (staff) → `{ rows: [{ place, outlets: [{_id, name}], source: 'auto'|'edited' }] }`; `PUT` (owner/manager) `{ rows: [{ place, outlets: outletId[] }] }` (pool outlets only: 400 `ROUTING_OUTLET_NOT_IN_POOL`; unknown place: 400 `UNKNOWN_PLACE`); `POST …/routing/reset { places? }`. Only edited rows are stored; the rest is worked out live (outlet in that city, then same province, then the rest, ties in `pool_outlets` order).

**Stock.** Pooled website stock = Σ over pool outlets that are active and ship of `max(0, stock_on_hand − online_buffer)`. With `website_display.stock: 'combined'` product reads show that number; with `'website_outlet'` they show the website outlet's minus its buffer. Checkout checks (stock check, holds, payment start, create) always use the pooled number. Holds are counted against the pool.

**Staff checkout plan** — `POST /order/:store_id/checkout-plan` (owner/manager/csr). Body:

```jsonc
{ "products": [ { "product": "…", "variant": "", "quantity": 2 }, { "product": "", "name": "Gift wrap", "price": 150, "quantity": 1 } ],
  "place": "Pokhara", "payment": "cod", "fulfilment": "delivery", "pickup_outlet": null,
  "code": "", "coupon": "", "gift_choices": {}, "removed_offers": [], "phone": "",
  "customer_id": "…", "override_delivery_charge": -1, "outlet": null }
```

- Custom lines go on parcel 1 (weight 0). `outlet` forces one parcel from that outlet (`chosen_by: 'staff'`); a short line is 400 `stock_error OUT_OF_STOCK` naming the outlet.
- Response `{ success, data }`, `data` = `{ plan_id (30 min), expires_at, pooled, split, place, cod_available, parcels: [{ index, outlet: {_id, name, city}, lines, weight, goods, customization, discount, delivery_base, delivery, total, advance, cod_to_collect }], totals, delivery_label, offers, advance, payable: { total } }`.
- It replaces client-side delivery maths on a pooled store: never compute a pooled store's delivery from the matrix.

**Create** — `POST /order/create/:store_id` and `/order/create-lead/:store_id` take `checkout_plan_id?` and `outlet?`:

- Valid plan → the quoted delivery is final (if routing changed meanwhile, the plan's total delivery is shared over the new parcels and the answer has `plan_changed: true`). Expired / unknown / mismatched plan → 409 `{ message, error_code: 'CHECKOUT_PLAN_STALE', plan }`: show the user the fresh plan and resend with `plan.plan_id` only after their yes. No plan id → the server works one out.
- `override_delivery_charge ≥ 0` is the whole checkout's delivery, put on parcel 1 (others 0).
- Payment on a split: `Paid` → every order Paid; `Partial` → `partial_payment_amount` shared by order total (remainder on parcel 1); one `PosBankTxn` with `orders[]` when an account is given.
- `client_request_id` is idempotent for the whole group (a repeat returns the same group).
- Response `{ status: 'success', _id, order_number /* parcel 1 */, checkout_group, orders: [{ _id, order_number, index, outlet: {_id, name}, total, delivery_charge, advance_due, amount_to_pay, status }] }`.
- `POST /order/sambad/create` is routed and split server-side (no plan); its response adds `checkout_group` and `orders`.

**Order fields** (null / absent on older orders): `checkout_group { id, index (1-based), count, reason: 'outlet' }` (`count` stays the original after a cancel) and `fulfilment { type, outlet, outlet_name, chosen_by: 'auto'|'staff'|'shopper' }` (pooled delivery orders get `type: 'delivery'`, `chosen_by: 'auto'`; Fulfil from sets `'staff'`). Each order keeps its own share in the usual fields: `delivery_charge`, `delivery_charge_before_promo`, `discount.d_value`, `advance.due`. The coupon / offer claim sits on parcel 1 only. Activity `fulfilment_routed` reads "Fulfilled by Pokhara (auto)".

- **List** `GET /order/:store_id` (paged) new params: `split=1` (`checkout_group.count > 1`), `checkout_group=<id>`, `outlet=<outletId>|mine` (the fulfilling outlet; `mine` = the user's `inventory_outlets`; a filter, not access control), `to_pack=1` (online, Pending/Processing, no courier booking, stock taken; pickups included). Rows add `checkout_group`.
- **Detail** `GET /order/:store_id/:order_id` adds `checkout_group` and `linked_orders: [{ _id, order_number, index, outlet: {_id, name}, status, payment_status, total, delivery_charge, logistics_status }]`.
- **Cancel one or all** — `POST /order/:store_id/:order_id/status` takes `group_scope: 'order'|'group'` (default `'order'`). `'group'` only with `status: 'Cancelled'` (else 400 `GROUP_SCOPE_CANCEL_ONLY`); it cancels every order of the group with no courier booking, each with its own full refundable (`refund.amount` ignored; `refund.paid_from` / `reason` apply to all), skips sent ones, and adds `group_results: [{ order_id, order_number, ok, skipped_reason?, message? }]`. Bulk status stays per order.

**One online payment for a group** (website). The shopper pays the group once; the group `Transaction` has `kind: 'group'`, `order: null`, `checkout_group`, `orders: [{ order, transaction, amount }]`, and one child transaction (`kind` absent / `'order'`, `parent` = the group) per order with a share above 0. `order.transaction` points at the order's own child. A `kind: 'group'` transaction has no `order`: for anything per order, use the children. Each order stores its own share (`Paid`, or `Partial` with `partial_payment_amount` = its share), so a refund of one parcel returns only that order's share. Reconcile gets one deposit for the group, rows per order.

**Holds across the pool.** On a pooled store a sale, write-off, transfer out or stock edit at outlet X asks when `pooledStock − unitsLeavingX < pooledHeld`. Same 409 as on any store, with extra fields on each line:

```jsonc
{ "message": "2 of Kurta (M) are held in website checkouts right now (5 online across stores). Sell anyway?",
  "needs_confirmation": { "code": "HELD_IN_CHECKOUTS", "action": "Sell anyway", "details": { "lines": [
    { "product_id": "…", "variant_id": "…", "name": "Kurta", "variant_name": "M", "wanted": 3,
      "in_stock": 5, "held": 2, "pooled": true, "outlet": "65a…03", "outlet_stock": 3 } ] } } }
```

`in_stock` / `held` are the pool's when `pooled: true`. Resend with `confirm: ['HELD_IN_CHECKOUTS']` only after the user says yes (POS sale, admin create, lead, Sambad, status, write-off, transfer, stock save all take it).

- `GET /inventory/pos-list/:store_id?outlet=X` items gain `held_online` (only when pooled and X is in the pool): `min(availHere, max(0, pooledHeld − (pooledStock − availHere)))`, `availHere = max(0, stock_X − buffer_X)`. Selling more than `availHere − held_online` asks.
- Light read: `POST /inventory/held-online/:store_id` (staff) `{ outlet, lines: [{ product, variant }] (≤200) }` → `{ success, pooled, lines: [{ product, variant, available_here, held_online }] }`.

**Between locations record (`FulfilmentEntry`)** — read-only, **only on pooled stores**. One entry when an order's stock is taken at an outlet (`fulfilled_by`) other than where the money was received (`received_by`: `online` = website payment, advance or COD settled to the store, located at the website outlet; or `outlet` = the pickup outlet when paid there). A reversal (negative values) on cancel, return or a refund with goods back; Fulfil from = a reversal at the old outlet + a new sale at the new one; an exchange's replacement order gets its own entry. No entry for a pickup paid at the same outlet. Fields: `order`, `order_number`, `checkout_group`, `kind: 'sale'|'reversal'`, `reason: 'placed'|'cancelled'|'returned'|'refund_goods'|'moved'|'exchange'`, `reverses`, `fulfilled_by`, `received_by {kind, outlet}`, `advance_online`, `lines [{product, variant, name, variant_name, qty, unit_price, unit_cost}]`, `units`, `goods_value` (after discount share), `cost_value` (batch COGS), `delivery_charge`, `at`. **There is no settled / open status and no settle action**; nothing is posted to the books. The courier fee is read live from `order.courier_fee`.

- `GET /omni-analytics/between-locations/:store_id?from&to&location?&received_by?=online|<outletId>&page=1&per_page=50` (owner/manager + analytics scope) → `{ range, locations: [{ outlet, sent {orders, units, value, cost}, returned {…}, delivery_charges, courier_fees, net {units, value, cost} }], matrix: { receivers, senders, cells: [{ received_by, fulfilled_by, orders, value, cost }] }, entries: { page, per_page, total, rows: [{ _id, at, order {_id, order_number}, checkout_group, kind, reason, fulfilled_by {_id, name}, received_by, units, goods_value, cost_value, delivery_charge, courier_fee }] } }`.
- Export: `POST /reports/:store_id { type: 'between_locations', format: 'csv'|'xlsx', from, to, locations?, options: { received_by? } }`. Columns: Date, Order, Checkout, Kind, Reason, Sent from, Received by, Units, Selling value (Rs), Cost (Rs), Delivery (Rs), Courier fee (Rs).

**Shipped for online** (any advanced store, read-only): `GET /omni-analytics/shipped-for-online/:store_id?from&to&outlet?` (owner/manager + analytics scope) → `{ rows: [{ outlet, orders, units, sales_value, cost_value, returns {orders, units, value, cost}, net_units, net_value, avg_hours_to_courier }] }`: online orders (pickups included) whose stock was taken at an outlet other than the website outlet, dated by when the stock was taken. Report type `shipped_for_online` in `POST /reports`. Sales totals elsewhere don't change (the place stays Online).

**Movement label:** on pooled stores the SALE movement of an online order taken at a non-website outlet has `stock_movement_logs.subtype: 'ONLINE_FULFILLED'` (in `GET /inventory/stock-movement-logs/:store_id` and `recent[].subtype` of `GET /inventory/product/:store_id/:product_id`). Show it as "Online order (fulfilled here)" with the order link.

### Admin create lead — `POST /create-lead/:store_id`

File: `task/admin-create-lead.ts`. Roles: owner/manager/csr. Nearly identical to `adminCreateOrder` except:

- `payment_status` enum `['Paid','Unpaid','Partial']` defaults to `'Unpaid'`.
- `customer_address` defaults `''` (not min-2 required); name/email/phone come from `customer_id`.
- No `payment_method` field in schema.
- **⚠ Blocked entirely when the store has `use_advanced_inventory` on** — handler returns "in maintainance". Only works on non-advanced stores.
- Custom line items supported (same mechanism as `adminCreateOrder`).

### Bulk status update — `POST /:store_id/bulk_status`

File: `task/update-status-bulk.ts`. Roles: owner/manager/csr. Body:

```
{
  "order_ids": ["<id>", ...],
  "from_status": "",                 // empty = don't filter by current status
  "status": "",
  "payment_status": ""
}
```

**Only allows transitions WITHIN the same inventory group** (this avoids inventory adjustment side-effects that per-order `updateStatus` handles individually):

- **Group 1** (dormant): `Inactive`, `Cancelled`, `Returned`
- **Group 2** (active pipeline): `Pending`, `Processing`, `Waiting Pickup`, `Dispatched`, `Delivered`

Cross-group transitions are blocked. `updateMany` matched on `from_status`. Response: `{ success: true }`.

### Order delete guard

`DELETE /:store_id/:order_id` (roles owner/manager/csr): order is **only deletable when** `status ∈ {Inactive, Cancelled, Returned}` **AND** `payment_status != 'Paid'`. Archives to `DeletedItems` collection first, then removes. Response: `{ success: true }`.

Bulk delete: `POST /:store_id/delete_bulk` (roles owner/manager) — same guard applied per order.

### Additional enums (numeric — orders / channels / SMS / logistics)

**`channel` (order_channel)** — `src/core/constants/status.ts:8`. Stored on the order as numeric `channel` (default `WEB:2`):

| Value | Name | Meaning |
|---|---|---|
| 1 | MANNUAL | Admin create (`/create/:store_id`) |
| 2 | WEB | Public storefront (default) |
| 3 | POS | POS sale |
| 4 | SAMBAD | Sambad marketplace |
| 5 | MARKETPLACE | Generic marketplace |

**`logistics`** — `status.ts:21`:

`NONE:0, ARAMEX:1, PATHAO:2, NCM:3, DASH:4, UPAYA:5, FABBUD:6, PICK_AND_DROP:7, DARAZ:8`

**`sms_events`** — `status.ts:58`:

`ORDER_RECEIVED:1, ORDER_PROCESSING:2, ORDER_DISPATCHED:3, ORDER_DELIVERING_TODAY:4, ORDER_DELIVERED:5` — fired by `updateStatus` transitions.

**Legacy `order_status` numeric enum** (`generic.constant.ts`, mostly unused by the string-based Order model — kept for backwards-compat):
`PENDING:1, PROCESSING:2, DISPATCHED:3, DELIVERED:4, CANCELLED:5, RETURNED:6, DRAFT:7`. The Order model stores `status` as a **String**; only the transaction/gateway layer uses numeric enums.

**Numeric `payment_status`** (`generic.constant.ts`): `UNPAID:1, PAID:2, PROCESSING:3, FAILED:4, REFUNDED:5` — again, legacy; the Order model's `payment_status` is a String.

**`discount.d_type`** on the order: `FLAT:1, PERCENT:2, SHIPPING:3` (numeric, from `discount` enum in `generic.constant.ts`).

### Per-handler enum acceptance (subtle differences)

- `updateStatus` `status`: `Inactive`, `Pending`, `Processing`, `Dispatched`, `Delivered`, `Cancelled`, `Returned`. **Does NOT include** `Draft`, `Waiting Pickup`, or `Completed` — those are set only at creation time or via bulk status update.
- `updateStatus` `payment_status`: **only** `Paid`, `Unpaid`, `Refunded`. `Partial` is not accepted here — use `changeOrderItems` or admin/POS create for that.
- `updateStatus` `payment_method`: accepts all 12 order-level strings (`cash`, `qr`, `fonepay`, `esewa`, `khalti`, `connectips`, `bank_deposit`, `card`, `nps`, `nabil_card`, `COD`, `Manual`). Optional.
- `adminCreateOrder` `payment_method`: same 11 as `updateStatus` **minus `Manual`** (`Manual` is auto-assigned when `payment_status='Paid'` with no method given).
- `posCreateOrder` `payment_method`: adds `split` (POS-only).
- Public `createOrder` `paymentMethod`: **free string**, no enum validation. Default `'COD'`, only `'COD'` special-cased downstream.

### Non-storefront create surfaces

**Sambad marketplace create** — `POST /sambad/create` (auth via `authFromApiKey()`, not user JWT). Handler `sambadCreateOrder`. Sets `channel: 4` (SAMBAD).

**POS QR poll** — `POST /pos-check-qr-status/:store_id` (owner/manager/csr). Client-side poll after `posCreateOrder` returns a `qr_data` blob (`{prn, socket_url, qr_payload, amount, extras}`). Returns `{ success: bool, paid: bool, ... }` — poll until `paid: true` or user aborts.

### ordered_products subdoc — full field list (`order.ts:157`)

```
image_url: String
product_id: String              // absent/undefined for CUSTOM items
product_name: String
price: Number
compare_at_price: Number
cost_per_item: Number
customization_charge: Number    // default 0
variant_id: String
variant_name: String
quantity: Number
remained_quantity: Number       // stock snapshot at order time (for advanced inventory)
sku: String
vat_type: String
discount_amount: Number         // default 0 — per-line discount (cashier / staff)
promo_discount: Number          // Offers: this line's share of the offers (NOT in discount_amount; the order total is in discount.d_value)
promo_allocations: [{promotion_id, amount}]
free_qty: Number                // Offers: units of this line that are free (gifts, buy X get Y)
custom_fields: [String]
categories: [String]
```

**Order-level `discount` object**: `{ discount_id, code, d_value, d_type }` where `d_type` is the numeric `discount` enum (`FLAT:1 | PERCENT:2 | SHIPPING:3`).

### partial_payment_amount handling (summary across handlers)

- **`adminCreateOrder`**: clamped to `min(amount, product_total)`. Only kept when `payment_status='Partial'` and must be `> 0`.
- **`posCreateOrder`**: for `split`, `partial_payment_amount = cash_amount`.
- **`changeOrderItems`**: `-1` = leave unchanged; `0` = clear (marks `Unpaid` if was `Partial`); `>0` = set + mark `Partial`.
- **Global integrity rule everywhere**: `discount.d_value + partial_payment_amount <= product_total` (`+ delivery_charge` in `changeOrderItems`).

## Offers (mount `/promotion`) — every store

Re-verified against `gigbig_backend@origin/dev` (2026-12-23). Code: `src/features/promotion/`. Plan: `docs/money/plans/offers.md`.

**Prefer the Blanxer MCP when it is connected**: `blanxer_list_offers`, `blanxer_get_offer`, `blanxer_create_offer`, `blanxer_update_offer`, `blanxer_set_offer_status`, `blanxer_quote_cart`, `blanxer_get_offer_performance` (and `blanxer_how_to { operation: 'create_discount_code' | 'create_automatic_offer' | 'buy_more_save_more' | 'buy_x_get_y' | 'free_gift' | 'bundle_offer' | 'offer_performance' }`). They check products, variants, categories and places first and merge partial edits for you. The routes below are what they call.

### Is the store on Offers?

**Yes, every store is, since 2026-10-20.** Don't look for `offers` in `store.plugins`: it only holds how offers look on the website (`details.display`) and most stores have no entry. `GET /public/promotions/{store_id}` → `enabled` is `false` only while Blanxer has the engine off on its servers; codes are coupons then. Old coupons move into Offers by themselves (same `_id`, codes and counts).

### Staff routes

Auth: Bearer JWT (from the `sk_` exchange), store role. Reads any staff; writes owner/manager.

| Method | Path | What |
|---|---|---|
| GET | `/promotion/{store_id}?state=all\|live\|scheduled\|paused\|ended\|draft\|archived\|personal&q=&kind=&channel=` | `{ data: Offer[], counts: {all, live, scheduled, paused, ended, draft, personal} }`. `personal` = loyalty / retention codes. `q` matches title or code |
| GET | `/promotion/{store_id}/summary?days=30` (or `from`/`to` YYYY-MM-DD) | `{ data: { days, revenue, orders, orders_share, discount, delivery_waived, gift_value, per_order, aov_with, aov_without } }` |
| GET | `/promotion/{store_id}/report?from=&to=&channel=web\|manual\|pos` | Analytics "By offer" |
| GET | `/promotion/{store_id}/{id}` | `{ data: Offer & { codes: Code[] } }` |
| GET | `/promotion/{store_id}/{id}/claims?page=&per_page=&channel=` | `{ data: Claim[], pagination }`; each claim has `order {_id, order_number, customer, phone, status, payment_status, payment_method, total}` and `with` (the order's other offers) |
| POST | `/promotion/{store_id}` | Create → `{ data: Offer }` |
| POST | `/promotion/{store_id}/{id}` | Update. **The body replaces the whole offer, and a missing field gets its default**: read it first and send everything back with your change (also `gifts`, `bxgy.levels`, `bundle.images` / `separate`, all of `display`). A used offer can't change `kind` / `method` |
| POST | `/promotion/{store_id}/{id}/status` | `{ status: 'active' \| 'paused' \| 'archived' }`. No hard delete; archive is final |
| POST | `/promotion/{store_id}/quote` | Staff quote, `channel: 'manual' \| 'pos'` (below) |
| POST | `/promotion/{store_id}/return-preview` | `{ order_id, items: [{product_id, variant_id, quantity}] }` → what a return refunds on an offers order (the kept items re-priced with the order's own offers) |

`Offer` = the promotion plus `state` (draft / scheduled / live / ended / paused / archived), `code` (the shared code, upper case, or null) and `numbers { uses, orders, discount, revenue }`.

### Create / update body (zod; errors come back as messages)

```
title (≤120), description?, kind: amount_off|free_delivery|bxgy|tiers|bundle|gift, method: automatic|code,
code? (required for method code; letters, digits, - and _; ≤40; unique in the store, any case),
status? active (default)|draft|paused, channels: ['web','pos','manual'] (min 1),
starts_at?, ends_at? (ISO dates; end after start), combines { product, order, delivery }, priority? 0–100, skip_on_sale?,
conditions { min_amount?, min_qty?, payment any|cod|online, places[], customers everyone|new|members|specific,
             member_tiers[], customer_keys[] (10-digit phones, for 'specific') },
limits { total?, per_customer? }   (null = unlimited)
amount_off    { value_type percent|fixed, value, max_discount?, scope {type all|categories|products, categories[], products[{product_id, variant_ids[]}]} }
free_delivery { value_type (percent), value (100 = free), max_discount? }
tiers         { basis qty|amount, scope, per_product, levels[{min, value_type, value, gifts?[{product_id, variant_id?, qty}] (≤5)}] }
              (each min bigger than the last, ≤10 levels; a level needs a value above 0, gifts, or both)
bxgy          { buy {basis qty|amount, min, scope}, get {qty, scope, value_type free|percent|fixed, value, add?{product_id, variant_id}}, repeat, max_free?,
                levels?[{buy, get}] (≤10; basis qty only; the highest step reached counts, once) }
bundle        { items[{product_id, variant_id?, qty}] (≥2 units), price_type price|percent|fixed, value, max_sets?, slug, image_url, images[] (≤8),
                separate (false = the set price only on the bundle product, not when the items are added one by one) }
gift          { trigger {basis amount|products, min_amount, scope?, min_qty}, items[{product_id, variant_id?, qty}], auto_add, stop_when_out }
display       { public, badge (≤30), headline (≤60), card_text (≤80), cart_text (≤140), top_bar_text (≤120),
                look ''|cards|bars|table, cover_image, cover_prompt, pack_images[],
                top_bar, offers_page, countdown, promo_link }
```

**Bundle offers are sold as a product** (`bundle.product_id`). That product keeps no stock of its own: its stock is the sets the items make (never stock it in). A price changed on that product (Edit Price & Inventory, bulk update / edit) and a name, short description or photos changed in Edit General Information become the offer's too (from 2026-11-04). A generated set photo (`POST /promotion/{store}/bundle-image`) is made in the store's product photo shape (`customization.image_ratio`: 1 = square, 2 = 4:5, 3 = 9:16); crop an uploaded `image_url` to the same shape.

- Fill the block named by `kind` (`'Fill in what the customer gets'` otherwise). Percentages ≤ 100.
- `amount_off` with scope `all` is an **order** offer; any other kind/scope is a **product** offer; `free_delivery` is a **delivery** offer.
- `combines` defaults (the dashboard's): product offers `{product:true, order:true, delivery:true}`; order offers and codes `{product:true, order:false, delivery:true}`; delivery offers `{product:true, order:true, delivery:false}`. Two offers combine only when both allow it.
- A taken code: HTTP 401 `{"fields":{"code":"The code X is already used by another offer"}}`.
- `display.public: false` keeps an offer off the website's lists (a code still works when typed).
- The server doesn't check that product, variant or category ids exist in the store: resolve them first (`/product/{store_id}`, categories from the store). The MCP does this for you.
- An archived offer can't be edited (`An archived offer can only be copied`); a used one can't change kind or method (`... Duplicate it instead.`).

### Quote before an order with a code

`POST /promotion/{store_id}/quote`:

```json
{ "channel": "manual",
  "products": [{ "product": "<id>", "variant": "<id or ''>", "quantity": 2 },
               { "product": "", "name": "Gift wrap", "price": 150, "quantity": 1 }],
  "code": "DASHAIN10", "place": "Pokhara", "payment": "cod", "phone": "9800000000",
  "customer_id": "<optional>", "outlet": "<pos outlet>", "removed_offers": [], "gift_choices": {},
  "no_delivery_offers": false }
```

Returns `data: { lines[] (allocations, promo_discount, net, free_qty, added_by), applications[], code {code, status applied|rejected, reason, message}, delivery {before, discount, after, pending}, totals {gross, product_discount, order_discount, promo_discount, goods, delivery, total}, messages[], server_time }`. It writes nothing.

- Quote first, tell the user the total and which offers apply, then create the order with the same lines and code.
- **Never add gift lines yourself.** Lines with `added_by` (gifts, free BXGY items) are added by the server on every create; sending them as products charges them as extra items.
- `no_delivery_offers: true` when staff type the delivery charge (the order's `override_delivery_charge ≥ 0` does the same).
- A once-per-customer code needs the customer's phone (`phone` or `customer_id`), else `need_phone`.

### Orders and offers

| Endpoint | Offer fields | Notes |
|---|---|---|
| `POST /order/create/{store_id}` (admin) | `code`, `removed_offers`, `gift_choices` | Offers first; the staff `discount` applies **after** them. `override_delivery_charge ≥ 0` turns delivery offers off. A rejected code fails with HTTP 400 `{message}` (the quote's `code.message`); nothing is created |
| `POST /order/create-lead/{store_id}` | same | same |
| `POST /pos/sale/{store_id}` and `POST /order/create-via-pos/{store_id}` | `code`, `removed_offers`, `gift_choices` | Cashier discounts apply after offers. Size the payment to the quoted total. A once-per-customer code needs `customer_id` / the customer's phone |
| `POST /order/{store_id}` (storefront) | `code`, `removed_offers`, `gift_choices` (older `coupon` _id still works) | A rejected code: HTTP 401 `{"fields":{"code": message}}`. Response adds `offers {applications, code, totals}` |
| `POST /order/change_order/{store_id}/{order_id}` | — | Send the lines as the order shows them; the server takes the free units out and re-prices with the offers **saved on the order** (not today's). `discount` is the staff's extra on top of the offers |

- Another order taking the last use between quote and create fails the order (HTTP 400): `"<title>" has just been fully used. Please review your order.` / `The code X has just been fully used...` / `You've already used "<title>".` Quote again.
- **Stock is the server's job, in both inventory modes.** Gifts and free units are real order lines at 100% off; they are held and taken from stock exactly like paid units (simple stores: `quantity`; advanced stores: the selling outlet's batches, FEFO, batch cost into cost of goods). A gift out of stock isn't added and never fails the order. Nothing in the order flow changes per mode because of offers; don't stock-adjust gifts by hand.
- Claims (the use of an offer) are reserved at the order, count once paid / delivered / completed, and go back on cancel, return, failed payment or an abandoned online checkout.

**Order fields:** `promotions[] {promotion_id, code, title, kind, class, method, amount, detail}`, `promo_total`, `delivery_charge_before_promo`; per line `promo_discount`, `promo_allocations[] {promotion_id, amount}`, `free_qty`. Product and order offer amounts are **inside `discount.d_value`** (so every total formula, courier COD and report stays right); a delivery offer lowers `delivery_charge` instead. `promo_discount` is **not** in the line's `discount_amount`. Older orders have none of these.

## Offer campaigns (mount `/offer-campaign`) — plugin `offer_campaigns`

Verified against `gigbig_backend@origin/dev` and a local run of it, 2026-12-23. A campaign rewrites the real prices of the chosen products at `start_at` and restores them at `end_at` (a job runs every minute). When to use it, and what to warn about: SKILL.md → "Offer campaigns and flash sales". MCP: `blanxer_list_offer_campaigns`, `blanxer_get_offer_campaign`, `blanxer_create_offer_campaign`, `blanxer_set_offer_campaign_status`.

`:s` = store id, `:c` = campaign id.

| Method | Path | What |
|---|---|---|
| GET | `/offer-campaign/:s` | `{ campaigns }`, newest first, at most 200 |
| POST | `/offer-campaign/preview/:s` | `{ discount_type, discount_value, selection_type, selection_criteria }` → `{ total, product_count, skipped, skip_reasons, sample[≤12] }`. Changes nothing |
| POST | `/offer-campaign/:s` | Create → `{ success, campaign, total, skipped }`, status `scheduled` |
| GET | `/offer-campaign/:s/:c?page=&limit=&status=` (limit ≤200) | `{ campaign, products[], counts, pagination }` |
| GET | `/offer-campaign/live/:s/:c` | Flash sales only: `{ status, live: { totals { sold, orders, in_checkout, available, checkouts_abandoned }, rows[], sold_out_at } }`; `live: null` otherwise |
| POST | `/offer-campaign/apply/:s/:c` | Start now |
| POST | `/offer-campaign/revert/:s/:c` | End now; prices go back |
| POST | `/offer-campaign/cancel/:s/:c` | Cancel one that hasn't started |
| POST | `/offer-campaign/resolve/:s/:c` | Work out the product list again before it starts (new products in the category, changed prices) |
| DELETE | `/offer-campaign/:s/:c` | Refused while it is active |

There is no edit route. Create, resolve, apply and revert need the plugin: without it they answer `Offer Campaigns is not installed. Enable it from Plugins first.`, and nothing starts or ends by itself.

- **On:** `POST /store/:s/update_plugin { "name": "offer_campaigns", "details": {} }` (owner / manager). Only when it is missing. Scheduled campaigns run again.
- **Off:** `POST /store/:s/delete_plugin { "name": "offer_campaigns" }`. Not while one is active: its prices would stay. The history is kept.

**Create body**

```json
{
  "name": "Weekend shoe sale",
  "discount_type": "percentage",
  "discount_value": 20,
  "price_strategy": "compare_price",
  "selection_type": "category",
  "selection_criteria": { "categories": ["<category_id>"] },
  "start_at": "2026-12-26T10:00:00+05:45",
  "end_at": "2026-12-28T23:59:00+05:45",
  "flash_sale": { "enabled": true, "hold_minutes": 3, "max_per_order": 2, "show_countdown": true, "show_stock_left": true, "notify_sms": false }
}
```

- `name` 1–120. `discount_type`: `percentage` (≤100), `fixed_amount` (rupees off) or `fixed_price` (every item gets this price, cheaper ones go **up**). `discount_value` > 0. New prices are whole rupees, never below 0.
- `price_strategy`: `compare_price` (default; the old price shows crossed out) or `direct` (only the price changes).
- `selection_type` and its `selection_criteria`: `all` → `{}`; `individual` → `{ product_ids }`; `category` → `{ categories }` (ids); `price_range` → `{ min_price, max_price }`.
- `flash_sale` is optional: `hold_minutes` 2–5 (default 3) keeps units for a shopper in checkout; `max_per_order` 0–100 (0 = no limit); `notify_sms` texts shoppers who asked to be told when it starts (it uses the store's SMS credit; they get an email either way if they left one).
- Status: `draft`, `scheduled`, `active`, `completed`, `cancelled`.

## Transactions (mount `/payment`)

Transactions are **gateway payment records** (one per online payment attempt) — separate from the order's own `payment_method` string. Model: `Transaction` (collection `transactions`).

### Routes

| Method | Path | Roles | Purpose |
|---|---|---|---|
| GET | `/payment/transactions/:store_id?status=<n>&page=<n>&with=<1\|2>&from=<iso>&to=<iso>` | owner/manager | List transactions |
| GET | `/payment/transactions/:store_id/settlement_history` | owner/manager | Settlement runs |
| GET | `/payment/transactions/:store_id/settlement/:settlement_id` | owner/manager | Settlement detail |
| GET | `/payment/dynamic_qr/check/:trans_id` | public | Boolean paid-yet check |
| GET | `/payment/subscription/:store_id` | owner/manager | Subscription plan + purchases |
| POST | `/payment/{fonepay,static_qr,dynamic_qr,card,esewa,khalti,npx,nabil_card}/init` | varies | Create a Transaction and start gateway flow |

### List transactions — `GET /payment/transactions/:store_id`

```
→ { total: { c: <count>, a: <sumAmount>, sc: <sumServiceCharge> },     // every row the filters match, all pages
    by_with: { blanxer: {c,a,sc}, store: {c,a,sc} },                    // same status + dates, ignoring `with`
    meta: { page, per_page: 50, total },
    transactions: [
      { _id, order:{customer_full_name,customer_phone_number,order_number},
        payment_method, amount, service_charge, with, wallet_referance_code,
        status, created_at }
    ] }
```

**Filters (all applied by the server):** `status` (default `2` RECEIVED if omitted or unparseable), `with` (`1` Blanxer collected it, `2` the store's own gateway), `from` / `to` (ISO date or date-time on `created_at`). A bad `with` or date is ignored, it does not empty the list. **`page` starts at 0**, page size = 50, sort `_id: -1`.

**⚠ Never sum or filter one page yourself.** A store can have hundreds of rows; `total` and `by_with` already cover every page. In status `2`, `by_with.blanxer.a − by_with.blanxer.sc` is what Blanxer still owes the store (a Blanxer-collected payment moves to status `4` when it is paid out); store-gateway rows stay in status `2` for good and never settle through Blanxer.

No order-side filter exists. **There is no "get one full transaction" endpoint** — the closest is the QR boolean check.

```
GET /payment/dynamic_qr/check/:trans_id       (public)
→ { "success": true }   // throws "Payment not received" unless status == RECEIVED
```

### Settlement history / detail

```
GET /payment/transactions/:store_id/settlement_history?page=<n>      (page starts at 0, 50 per page)
→ { meta:{page,per_page,total},
    summary:{ c, transactions, paid, sc, net },      // paid payouts only, all pages; net = paid − sc
    transactions:[ Settlement{ _id, settlement_id, status, total_paid, total_service_charge, total_transactions, created_at } ] }

GET /payment/transactions/:store_id/settlement/:settlement_id
→ { settlement:{…}, transactions:[ {…full incl. dump, quick_receipt_id} ] }
```

`status` is `settled` (or absent on old payouts) when the money was sent; `failed`, `awaiting_settlement` and `pending` payouts are listed too and are **not** money received. The detail call takes the Settlement's `_id`; `settlement_id` is the bank's transfer reference.

Errors with `not_allowed` if the settlement doesn't belong to the store.

### Subscription

```
GET /payment/subscription/:store_id
→ { subscription:{plan, last_billing_amount, last_billed, next_billing, status},
    purchases:[…20 recent PurchaseHistory entries] }
```

Subscription/SMS purchases live in `PurchaseHistory` (collection `purchase_history`) — **separate model** from `Transaction`. Fields: `store, user, payment_method, amount, wallet_referance, status, txn_for (SUBSCRIPTION|SMS), txn_key (premium_quaterly|premium_yearly|platinum|premium|plus), source_verified, purchase_code, dump, timestamps`. Plan durations via `extractPlanDuration`: `premium_quaterly` = 3 months, `premium_yearly` = 12 months.

### How a Transaction gets created (`initForPayment`)

Every `POST /payment/*/init` endpoint routes into `initForPayment(payload, type)`:

- `amount = product_total_price + customization_total + delivery_charge - discount.d_value`
- **Service-charge rate by plan**: default `0.039`, `platinum: 0.0275`, `premium: 0.03`, `plus: 0.03`.
- `service_charge = 0 when with == STORE`, else `rate * amount`.
- Creates `Transaction` with `status = AWAITING_PAYMENT (1)`, `with = tsnWith || BLANXER`, `payment_method` mapped from the init type.
- Sets `order.transaction = trans._id`, `order.payment_status = "Processing"`.

On confirmation (`onPaymentSuccess`), a SYSTEM comment is logged and `onOrderPaid` fires.

### Transaction model fields

`store` (ref Store, required), `order` (ref Order, required), `payment_method` (Number, default `COD`=1), `amount` (Number), `service_charge` (Number), `settlement_session` (String), `settlement_id` (ref Settlement), `is_billed` (Bool), `wallet_referance_code` (String, gateway trace id), `return_url` (String), `status` (Number, default `AWAITING_PAYMENT`=1), `with` (Number, default `BLANXER`=1), `source_verified` (Bool), `purchase_code`, `purchase_code_active`, `quick_receipt_id`, `dump` (Mixed — raw gateway payload), `created_at`/`updated_at`.

Indexes: `{order}`, `{store}`, `{status,with,_id,created_at}`, `{status,store,_id}`.

### Transaction enums

**`transaction_status`**:

| Value | Name | Meaning |
|---|---|---|
| 1 | AWAITING_PAYMENT | Default on create |
| 2 | RECEIVED | Payment confirmed by gateway |
| 3 | FAILED | Payment failed |
| 4 | SETTLED | Funds settled to store |
| 5 | REFUNDED | Refunded |
| 6 | BILLED | Billed |
| 7 | AWAITING_SETTLEMENT | Received, pending settlement |

**`transaction_with`**: `1` BLANXER (Blanxer collects, service charge applies) · `2` STORE (own gateway, `service_charge = 0`).

**`transaction_for`** (on `PurchaseHistory`, not `Transaction`): `1` SUBSCRIPTION · `2` SMS.

**`payment_methods`** (numeric, gateway layer): `0` NONE · `1` COD · `2` FONE_PAY · `3` CONNECT_IPS · `4` CARD · `5` ESEWA · `6` BANK_DEPOSIT · `7` KHALTI · `8` QR · `9` CASH · `10` NPS · `11` NABIL_CARD · `20` OTHERS · `99` EARLY_ADOPTER_REWARD.

Reverse lookups (`invertBy` maps) exposed for `transaction_status`, `payment_methods`, `transaction_with`.

## Analytics / Reporting

Spread across 5 mounts. Date-range handling differs per feature — noted per endpoint.

### `/analytics` (storefront + dashboard)

```
GET /analytics/:store_id?from=&to=&mode=&outlet=       (auth; ⚠ NO Zod validation)
  mode: 1=ORDER, 2=PRODUCT, 3=STORE_VIEW
→ { data: [{ _id, ordered_products[], product_total_price, delivery_charge, net_profit, created_at }],
    visitors }   // visitors populated only when mode==ORDER

GET /analytics/dashboard/:store_id                     (auth; fixed today/7d/14d windows, no params)
→ { visitors, week_day, day,
    order: { today[], last_week[], two_week_timeseries[] } }

GET /analytics/dashboard/daily/:store_id?start_date=&end_date=   (any member; default last 7d)
→ { day, last_updated,
    basic_stats: { revenue, discount, delivery_charge, cod_amount, quantity },
    status_breakdown, payment_status_breakdown, payment_method_breakdown, payment_method_revenue,
    logistics_breakdown, most_ordered_products[top10], low_stocks[<5] }

GET /analytics/app/dashboard/:store_id                 (any member; current month + today)
→ { current_month:{name, total_order, revenue, delivery_charge},
    today:{total_order, average_order_value, revenue, delivery_charge},
    analytics:{pending, processing, delivered, dispatched},
    recent_orders[30 non-POS] }

POST /analytics/ping/:store_id                         (⚠ public; records STORE_VIEW)
→ { "s": 1 }
```

Excludes `Cancelled`/`Returned`/`Inactive` orders from all counts. Dates: `from → startOf day`, `to → endOf day`.

### `/omni-analytics` (owner/manager with analytics access)

**Send whole days (`YYYY-MM-DD`), not timestamps:** these routes round a timestamp up to the end of its Nepal day, which adds a day.

- `GET /omni-analytics/labels/:store_id?from=&to=&channels=&locations=` — orders, net sales, returns and average order per order label (Instagram, Facebook, …), plus the true `total`. An order with two labels counts in full under both, so use `total`, never the sum of the rows; label `''` = orders with no label.
- `GET /omni-analytics/traffic/:store_id?from=&to=&compare=prev&granularity=day|week|month` — website visitors and where they came from (sources are recorded from 2026-10-29).
- `GET /omni-analytics/overview/:store_id?from=&to=&compare=prev&locations=&channels=` — totals and the split by place, channel, payment, staff, city and hour, with the period before; `customers/:store_id` — new, returning, top buyers. Also `trend`, `location`, `products`, `places`.
- **Totals come from a daily summary that is refreshed every 5 minutes**, so an order made a moment ago may be missing.
- `between-locations` and `shipped-for-online`: see "Pooled stock".

### `GET /reports/preview/:store_id` (owner/manager) — the dashboard's reports as rows

`?type=&from=&to=&locations=&channels=&limit=` (≤1000 rows a table) → `{ title, summary, tables: [{ name, columns, rows, more, note }] }`. Types include `sales_register` (`per_line=1` = one row per item), `payments_collections`, `returns_register`, `branch_pnl`, `sales_by_product`, `channel_location_summary` (`granularity=day|week|month`) and `party_statement` (`party_type=supplier|customer&party_id=`). `POST /reports/:store_id` makes the file version.

### `/sales_overview/:store_id?from=&to=&outlet=`

**⚠ Public — no auth middleware.** Returns a **raw unwrapped array** of order objects (not `{orders: [...]}`). Date filter applies only if both `from` and `to` parse as valid ISO strings. `outlet` applies only if a valid Mongo id. Excludes cancelled/returned/inactive.

Fields per order: `order_number, partial_payment_amount, logistics, customer, review, labels, payment_status, payment_method, discount.d_value, customer_phone_number, customer_full_name, customer_address_city, product_total_quantity, product_total_price, delivery_charge, status, slug, created_at, updated_at, ordered_products, customer_email, channel, referred (full_name, role)`.

### `/pos-reports` (owner/manager · default range epoch→now · timezone Asia/Kathmandu)

All match POS-channel orders with `status != 'Cancelled'`. Shared expressions in `task/utils/report-helpers.ts`:

```
NET_REVENUE_EXPR = max(0, product_total_price − Σ item.discount_amount − cart discount.d_value)
TAX_EXPR         = pos_tax_amount
AMOUNT_PAID_EXPR = Σ PAID pos_payments.amount
```

| Endpoint | Query | Returns |
|---|---|---|
| `GET /pos-reports/sales-summary/:store_id` | `from, to, groupBy(day\|week\|month), format(json\|csv)` | `{buckets[], totals}` — `total_sales, order_count, items_sold, taxAmount, itemDiscountTotal, cartDiscountAmount, amountPaid, total_refunded, returnsCount, netSales, balance, cogs, grossProfit`. Refunds merged from `PosReturn` by return date. |
| `GET /pos-reports/sales-by-product/:store_id` | `from, to, format` | `{products[]}` — `product_id, variant_id, product_name, variant_name, sku, quantity_sold, total_revenue, discount, tax, total_cost, gross_profit`. Tax apportioned per line by revenue share. |
| `GET /pos-reports/sales-by-location/:store_id` | `from, to` | `{locations[]}` per outlet — `outlet_id, outlet_name, total_sales, amountPaid, order_count, items_sold`. |
| `GET /pos-reports/sales-by-staff/:store_id` | `from, to` | `{staff[]}` — `user_id, name, email, total_sales, amountPaid, order_count, items_sold, avg_order_value, returns`. |
| `GET /pos-reports/sales-by-payment/:store_id` | `from, to` | `{methods[]}` — `method_type, method_name, total_amount, transaction_count, credit_count`. Normalizes CASH/COD→CASH, QR→QR. |
| `GET /pos-reports/inventory-value/:store_id` | `outlet?` (no dates) | `{outlets[], grand_total}` — `total_units, total_cost_value, sku_count` from active batches with quantity > 0. |
| `GET /pos-reports/expenses-by-category/:store_id` | `from, to` | `{categories[], grand_total}` — `category_id, category_name, total_amount, count`. |
| `GET /pos-reports/profit-loss/:store_id` | `from, to` | Flat P&L: `gross_revenue, total_discounts, taxCollected, total_refunds, return_count, net_revenue, total_cogs, gross_profit, total_expenses, net_profit, order_count, margin_percent`. Combines orders + PosReturn + Expense. |

### `/pos` shift reports (owner/manager/csr)

```
GET  /pos/shift/:store_id/open                    → currently-open shift for this cashier
GET  /pos/shift/:store_id/:id/preview             → { shift, defaultCashAccount, preview }
GET  /pos/shifts/:store_id                        → list shifts
POST /pos/shift/:store_id/:id/close               → same reconciliation object as preview
```

Uses `reconcileShift` — returns `IShiftReconciliation`:

```
{ sales, cash_sales, bank_sales, qr_sales, other_sales, items_sold,
  voids, cash_refunds, cash_expenses, paid_in, paid_out, returns,
  expected_cash (= opening_cash + cash_sales − cash_refunds − cash_expenses + paid_in − paid_out),
  order_count (non-cancelled) }
```

`GET /pos/activity/:store_id` (owner/manager) — audit log, not metrics.

### Bank & cash accounts plugin (`money_accounts`, backend PR #360)

- Installed = `money_accounts` in `store.plugins` (`GET /store/:store_id`). Without it the dashboard hides every account picker and screen; money taken with no account waits in Finance → Reconcile.
- `POST /pos-finance/accounts-plugin/:store_id/install` (owner / manager, every branch) → `{ success, installed, channels: [{ channel, account, name, how: 'created' | 'linked' }] }`. Creates and links an account for each connected online gateway (one per money type), BlanxerPay's payout account and the counter Fonepay QR per merchant; a channel already in a live account is kept; running again makes nothing new. **The owner installs it from the dashboard; don't call it on your own.**
- `POST /pos-finance/accounts-plugin/:store_id/uninstall` → `{ success }`. Hides the screens; accounts, entries and links stay.
- A store's first account made by hand (`POST /pos-finance/bank-accounts/:store_id`) installs the plugin too.
- While installed, saving a payment setting (a gateway turned on, the counter Fonepay connected) gives the new channel its account; `pos_fonepay_account` is no longer needed on connect.
- `POST /pos-finance/customer-entry/:store_id/:customer_id` `type: PAYMENT`: `shift_id` and `bank_account` are optional. With neither, the orders are paid and their money waits in Reconcile.

### `/pos-finance` per-entity balances/ledgers (not dashboards)

All any-store-member reads:

- `GET /pos-finance/supplier-balance/:store_id/:id`
- `GET /pos-finance/supplier-ledger/:store_id/:id`
- `GET /pos-finance/customer-balance/:store_id/:id`
- `GET /pos-finance/customer-ledger/:store_id/:id`

Reporting-adjacent (financially aggregated) but per-entity, not store-wide dashboards.

## Daily work routes (read from `gigbig_backend@origin/dev`, 2026-12-23)

`:s` = store id, `:o` = order id. Owner / manager unless said. Show the user first, then send; see SKILL.md → "Money, returns and other daily work".

**COD paid out by couriers** (`/pos-finance`)

| Method | Path | What |
|---|---|---|
| GET | `/cod/:s?status=pending&courier=&from=&to=&q=&page=&limit=` (≤200) | Orders whose COD the courier still holds |
| GET | `/cod/:s/summary`, `/shortfalls`, `/settlements` | Totals per courier; short payouts; past payouts |
| POST | `/cod/:s` | `{ deposit_account?, courier?, settlement_ref?, date?, lines: [{ order, collected, delivery_charge, note? }] }` |
| POST | `/cod/:s/remit-matching` | Every matching order at once: `{ courier?, from?, to?, deposit_account?, settlement_ref?, date?, fee_default, limit }` (≤1000). Repeat until `remaining` is 0 |
| POST | `/cod/:s/recover` | `{ remittance, order, amount, date?, deposit_account?, note?, client_request_id }` |

**Suppliers and accounts** (`/pos-finance`)

- `POST /supplier-entry/:s/:supplier` `{ type: 'PAYMENT' | 'PURCHASE' | 'RETURN', amount, date?, reference?, notes?, payment_method: 'CASH' | 'BANK', bank_account?, client_request_id }`
- `POST /bank-transfer/:s` `{ from_account, to_account, amount, client_request_id }`

**Orders after booking** (`/order`)

- `POST /:s/:o/fulfil-from { outlet }` — ship from another outlet. Refused when "Fulfil from any outlet" is off.
- `POST /:s/:o/{dash,daraz,hello-service}/cancel { reason }`; `POST /:s/:o/ncm/return { reason? }`; `POST /:s/:o/ncm/redirect { name, phone, address, cod_value? }`. NCM has no cancel.
- `POST /:s/:o/hello-service { city_id, city_name, service_type (1-3), parcel_type_id, shop_id, cod_value, quantity, weight, note, nearby_landmark, alternate_phone }`. The ids come from `GET /order/hello-service-options/:s` and `GET /order/hello-service-cities/:s`.

**Stock**

- `GET /inventory/batch/:s?supplier=` — batches from one supplier.
- `POST /inventory/update-batch { store_id, outlet_id, batch_id, mfg_date?, expiry_date?, bin_location? }` — dates and bin only.
- `GET /stock-alert/demand/:s` — "notify me" sign-ups per product; `GET /stock-alert/subscribers/:s?product=`; `POST /stock-alert/clear/:s { product }`.

**Size guides:** `GET /size-guide/all/:s`; `POST /size-guide/:s { name, content }` (HTML), `/size-guide/:s/:id` to edit; `DELETE /size-guide/:s/:id`. Link one with `size_guide` on `POST /product/variant_inventory/:s/:product`; that route replaces the variants, so send all of them.

**Forms:** `GET /forms/:s`, `GET /forms/:s/:form/submissions`.

**Loyalty:** `GET /membership/:s`; `POST /membership/:s { name, phone_number, email?, tier? }`; `POST /membership/:s/:member/adjust { points, note }` (points can be negative; `note` is required). **Adjust has no request id: a repeat adds the points again.** Read the balance first. Setup: `/membership/config/:s`, `/membership/rewards/:s`.

**Barcode PDF:** also takes `code_type: 'qr'`, `crossed_as_mrp` and the `jewelry_tag_90` label.

## Cross-cutting caveats to code around

- **Transaction list: filter on the server, never on a page** — `with`, `from`, `to` are query params and `total` / `by_with` cover every page (`page` starts at 0). It lists online gateway payments only; for payment analytics across every method use `/pos-reports/sales-by-payment` or `/analytics/dashboard/daily`.
- **`/sales_overview` is public and unwrapped** — don't rely on it for authed contexts; treat with care. No auth means no store-role validation.
- **`/analytics/:store_id` skips Zod** — send clean params. `mode` is numeric (`1`/`2`/`3`), not string.
- **Custom line items only work on admin/POS/lead/change endpoints** — never public checkout, which requires real catalog `product_id`s.
- **Order `payment_method` (string) ≠ `payment_methods` (numeric)**. The string lives on the order; the number lives on the transaction/gateway layer. Don't cross-reference them.
- **`payment_method` change is blocked** on `/status` once a gateway `Transaction` already exists — can't overwrite gateway records.
- **`/inventory/*` returns empty on non-advanced stores** — use `/product/pos/{store_id}` for stock reads instead (this is separate from the "no auth on `/sales_overview`" caveat).
- **Date-range semantics differ per feature**: `pos-reports` uses `new Date(from)` with defaults epoch→now; `sales_overview` requires both `from` and `to` as valid ISO or the filter is skipped; `store_analytics` applies `startOf`/`endOf` day.
- **`outlet` filter** only exists in `/analytics/:store_id`, `/sales_overview`, `/pos-reports/inventory-value`. Other `pos-reports` group by outlet but don't filter by it.

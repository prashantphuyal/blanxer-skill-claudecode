---
name: blanxer-skill
description: End-to-end automation for a Blanxer vendor store (app.blanxer.com) via direct API. Covers bulk product upload from CSV/Excel/paired bill images, per-outlet stock-in; asks to add/upload/import/adjust/transfer/delete/reprint products, inventory, or labels; asks to set, add, remove, or bulk-edit product tags (coming_soon, no_price, main, team_order, show_color_chips, mirrago_tryon, rd_/ard_ redirects, key:value and seller:<name> facets); asks about orders (create, edit, status change, POS sale, custom line items, cash+QR split, a code on an order), offers or discount codes (BOGO, tiers, gifts, bundles, free delivery, coupons), offer campaigns and flash sales (a scheduled sale that changes real prices, countdown, sold live), transactions/settlements/subscription, analytics (sales report, P&L, daily overview, shift close), delivery charges or categories; handwritten bill images; supplier lookup, batch discovery, stock reconciliation, or product deletion cleanup. Skip only when the user explicitly wants Blanxer's native CSV importer or the dashboard UI. Also for wrong cost price, profit or margin ("profit shows 0% or 100%") and batch cost correction. Also for pooled stock (selling online from several outlets), split checkouts / parcels, delivery charge per outlet, the between-locations report, the outlet limit, stock transfers waiting for approval, sales by order label, or website traffic sources.
---

# Blanxer Product Upload

This skill lets you push products into a Blanxer vendor store directly via the API. Auth is a single Blanxer API key (from **Store Setting → API Key**); the key exchanges for a short-lived JWT, and the JWT covers every subsequent call. No browser tab, no session tokens.

The flow is two POSTs per product: create the product, then stock it into an outlet. Both calls are bearer-token authed against the user's logged-in session.

If a file `LOCAL.md` exists beside this one, read it first: it holds notes for the stores handled on this computer (it is never committed).

## When to use

Trigger as soon as you see any of:

- A reference to Blanxer (the vendor app at `app.blanxer.com`).
- A CSV/Excel/screenshot with rows of products plus quantity, cost, and selling price — especially the bill format with columns "Product Name", "Quantity (pieces)", "Cost Rate (Rs.)", "Selling Rate (Rs.)".
- A request to "upload these to my store", "add to inventory", "stock in 40 items at Main Branch", etc., when a Blanxer tab is open.

## What you need before running

**Rule: don't guess prerequisites. Never invent an API key, outlet, channel, or CSV path if the user hasn't specified.** A single upfront question is much cheaper than uploading 40 products to the wrong outlet.

### Minimum to start (ask up front, in ONE short message)

Only two things are needed just to load the skill — everything else depends on which workflow the user picks:

1. **Blanxer API key** — 59-char `sk_…` from **Store Setting → API Key**. Ask the user to paste it or set `BLANXER_API_KEY` in the env. Nothing else works — session tokens, DevTools localStorage, and Chrome-tab injection are all deprecated. The key gets exchanged for a short-lived JWT via `POST /api-key/check` (details in "Auth options" below).
2. **What are we doing?** — offer the common flows and let the user pick:
   - Upload products from CSV/Excel/paired bill images
   - Reprint barcode labels for existing products
   - Adjust inventory (stock-in / write-off / transfer / count correction)
   - Set or bulk-edit product tags (special tags, seller/facet tags) on existing products
   - Delete products cleanly (write-off orphan stock, then delete)
   - Orders / transactions / analytics query
   - Offers and discount codes (create, change, pause, check how they do)

Do NOT batch-ask for outlet, CSV path, channel, images, delay, etc. in the opening question. Those are workflow-specific and irrelevant if the user just wants a report or a label reprint. Ask them **only** after the user picks a workflow.

### After the user picks a workflow — the workflow-specific inputs

Ask for whichever of these are relevant to what they picked, and only then:

**Upload / stock-in / inventory adjust flows** need:

- **CSV path or bill-image folder.** If the user hasn't given one, ask. If you don't have filesystem access to the folder, call `request_cowork_directory` (typically `~/Downloads`).
- **`outlet_id` / outlet name** (e.g. "Main Branch"). Resolve via `GET /inventory/outlets/:store_id`. If multiple match or none, list options and ask — don't pick.
- **Product channel.** Codes: **Website = `2`**, **POS = `3`**, **All = `1`**. Default POS for stock-in flows from handwritten bills. Confirm if intent is unclear. **On plan `pos` (no website, unlike Platinum) always use POS (`3`)**: never Website or All, and skip images and the 20-character description, which only the storefront needs. The POS plan is sold and renewed by the sales team: never quote a POS price or try to buy or renew it; point the owner to Contact sales on WhatsApp (+977 9802344850).
- **Delay between products.** Default 3s. Ask if the batch is >100 or the user wants faster/slower.
- **Tags.** Optional, but ask once — a store that uses seller/facet tags wants them set at create time, not back-filled. Accept a whole-run list (`BLANXER_TAGS`) or a per-row `tags` column. Full vocabulary and semantics in "Product tags" below.
- **Images (Website / All channels only).** For POS-only uploads, skip. For Web/All:
  - Ask whether the user has images ready (folder path? one image per row? URLs in a column?).
  - Fetch `customization.image_ratio` via `GET /store/{store_id}` and translate: `1`=1:1 square, `2`=4:5 portrait, `3`=9:16 portrait (the dashboard's labels and its photo cropper; older notes that said 4:3 / 16:9 were wrong and cropped photos landscape).
  - **Ask upfront: crop yourself (agent) or user pre-crops?** The storefront shows each photo at its own shape (it never reads `image_ratio`); the dashboard crops new uploads to that ratio, which is what keeps product cards uniform. A photo uploaded uncropped makes its card a different height. Options:
    - User pre-crops → just upload as-is.
    - Agent auto-crops → use `sips`, Pillow (`ImageOps.fit`), or ImageMagick to center-crop to the target ratio before uploading. Confirm the ratio before batch-processing.
  - **Don't pre-convert format.** Server auto-converts raster images (JPG/PNG/HEIC) to **WebP quality 95** via sharp on upload; the returned `file_url` will end in `.webp`. SVG passes through unchanged.
  - **No code-level file-size cap**, but downscale phone photos to ~2000 px on the long edge to avoid upstream gateway caps and memory pressure. Corrupt/undecodable bytes cause a `500`.

### External-image pipeline (marketplace CDN URLs → your store's CDN)

When the source is a spreadsheet full of external image URLs (Daraz-style `static-01.daraz.com.np/...`, Shopify CDNs, generic marketplace exports), **always re-host on the store's CDN before creating the product** — don't just paste the external URLs into `image_urls`. External URLs technically work (verified 2026-07 on a demo store with Daraz), but:

- Marketplaces can hotlink-block at any time (referrer checks change).
- The storefront doesn't get the WebP q95 conversion → slower renders + more bandwidth.
- No warranty the source URL persists.
- Fixing bad `image_urls` later requires a separate edit endpoint (see "Product-edit endpoints" section). Cheaper to re-host up front than to patch afterwards. Note: `PUT/PATCH /product/{store}/{pid}`, `POST /product/edit/…`, `POST /product/{store}/edit/{pid}` all 404 — the update route is **not** at the create path.

**Full pipeline for external URLs (Website/All uploads):**

1. **Download** the source URL to a temp file. Send a browser `User-Agent` (marketplace CDNs sometimes 403 plain urllib).
2. **Auto-trim dark background** so the product isn't dwarfed by studio backdrop. Marketplace studio shots frequently have 15–40% black/dark-gray padding on the sides (e.g. bag photos with a black-on-black backdrop). Use a brightness-threshold bbox trim (Pillow snippet below). Skip if the source is already a clean lifestyle shot.
3. **Center-crop to the store's `image_ratio`** using `ImageOps.fit`. Ratios: `1`→`(1,1)`, `2`→`(4,5)`, `3`→`(9,16)`. Resize the long edge to ~1200–1600 px.
4. **Already uploaded?** Before uploading, look the photo up: `GET /file/{store_id}/images?source_hash=<sha-256 hex of the original file, before cropping>` (or `?q=<part of the file name>`). A hit's `items[0].file_url` goes straight into `image_urls`; don't upload a copy. Older backends answer this route with an error: just upload.
5. **Upload** each cropped file to `POST /product/{store_id}/file` (multipart, `upload_purpose=product_image`, plus `source_hash=<that sha-256>` so it's found next time). Response is `{file: {file_url: "https://<cdn host>/uploads/<store_id>/product_image-<name>-<nnnn>.webp", ...}}` — server auto-converts to WebP q95. **Store `file_url` exactly as returned; never build or rewrite the host yourself.** The host moved in 2026-11 (`cdn2.blanxer.com` → `d1ini6dz8s87i5.cloudfront.net`, see "Auditing and repairing broken product images").
6. **Create the product** with `image_urls: [<file_url1>, <file_url2>, ...]` in the order you want them shown. First URL is the thumbnail.

**Pillow helper — dark-background trim + ratio crop:**

```python
from PIL import Image, ImageOps, ImageChops, ImageStat

RATIO_MAP = {1: (1,1), 2: (4,5), 3: (9,16)}  # 2 and 3 are PORTRAIT

def trim_dark_bg(im, threshold=25):
    """Trim near-black borders. threshold=25 catches studio black + dark gray backdrops.
    Returns the cropped image or the original if no trimmable border."""
    gray = im.convert("L")
    stat = ImageStat.Stat(gray.crop((0,0,im.width,1)))
    if stat.mean[0] > threshold * 2:  # not a dark backdrop, don't touch
        return im
    bg = Image.new("L", gray.size, 0)
    diff = ImageChops.difference(gray, bg)
    diff = diff.point(lambda p: 255 if p > threshold else 0)
    bbox = diff.getbbox()
    if not bbox: return im
    # Safety: don't trim more than 40% off any side
    l, t, r, b = bbox
    max_trim_x = int(im.width * 0.4); max_trim_y = int(im.height * 0.4)
    l = min(l, max_trim_x); t = min(t, max_trim_y)
    r = max(r, im.width - max_trim_x); b = max(b, im.height - max_trim_y)
    return im.crop((l, t, r, b))

def prep_for_store(src_path, out_path, image_ratio_code, target_long_edge=1400):
    im = Image.open(src_path)
    im = ImageOps.exif_transpose(im).convert("RGB")
    im = trim_dark_bg(im)
    ar_w, ar_h = RATIO_MAP.get(image_ratio_code, (1,1))
    if ar_w >= ar_h:
        tw = target_long_edge; th = int(target_long_edge * ar_h / ar_w)
    else:
        th = target_long_edge; tw = int(target_long_edge * ar_w / ar_h)
    im = ImageOps.fit(im, (tw, th), method=Image.LANCZOS, centering=(0.5, 0.5))
    im.save(out_path, "JPEG", quality=92)
```

**Multipart upload snippet:**

```python
import io, uuid, urllib.request, json, mimetypes
def upload_to_blanxer(store_id, token, cf_headers, file_path):
    boundary = f"----blanxer{uuid.uuid4().hex}"
    mime = mimetypes.guess_type(file_path.name)[0] or "image/jpeg"
    body = io.BytesIO()
    def w(s): body.write(s.encode() if isinstance(s,str) else s); body.write(b"\r\n")
    w(f"--{boundary}")
    w('Content-Disposition: form-data; name="upload_purpose"'); w(""); w("product_image")
    w(f"--{boundary}")
    w(f'Content-Disposition: form-data; name="file"; filename="{file_path.name}"')
    w(f"Content-Type: {mime}"); w("")
    body.write(file_path.read_bytes()); w("")
    w(f"--{boundary}--")
    req = urllib.request.Request(
        f"https://api.blanxer.com/product/{store_id}/file",
        data=body.getvalue(),
        headers={"Authorization": f"Bearer {token}",
                 "Content-Type": f"multipart/form-data; boundary={boundary}",
                 **cf_headers},
        method="POST")
    return json.loads(urllib.request.urlopen(req, timeout=60).read())["file"]["file_url"]
```

**Parallelism**: image upload is the slow phase. For >20 products, run steps 1–4 in a thread pool (5–10 workers) — the create step in step 5 stays sequential.

**Fail-soft**: if one image fails, still create the product with the URLs that succeeded; log the failed source URL for later manual retry.

**When to skip re-hosting**: only if the batch is a throwaway/demo AND the source CDN is known-stable AND the storefront's rendering perf doesn't matter. In every real upload, re-host.

**Reprint labels** needs: product IDs (or a name substring — the reprint script accepts `BLANXER_PRODUCT_QUERY`). Nothing else.

**Delete products** needs: the product IDs to delete. Warn about the write-off-first orphan-stock recipe (see `references/api.md` → "Deleting a product cleanly") before executing.

**Orders / transactions / analytics** need: date range (or use defaults per endpoint) and, for POS reports, optional groupBy/format. See `references/api.md`.

**Offers / discount codes** need: what the customer gets, on which products or categories, the dates, and any limits (total uses, once per customer, minimum order). Check the store is on Offers first (see "Offers and discount codes" below).

Never fabricate an answer. Restate what you're about to do in a one-line dry-run summary (see step 3 of the workflow) before firing any batch mutation.

### Auth options — how to send credentials

**Only one supported path: Blanxer API key.** The `sk_…` key is the sole credential — session bearer tokens, DevTools-copied `blanxer_access_token` values, and Chrome-tab injection are all deprecated for this skill. If the user doesn't have a key, direct them to their Blanxer dashboard: **Store Setting → API Key** to generate one. The key is 59 chars, starts with `sk_`, and embeds the `store_id` in chars 3..27.

**Storage — never persist the key inside this skill's folder.** Prefer, in order: (a) prompt-each-run and pass via env var (`BLANXER_API_KEY=sk_...`) to the script, (b) shell-level env var the user has set in `~/.zshrc` / macOS Keychain via `security find-generic-password`, (c) macOS Keychain lookup. Never log the key, never echo it into a saved transcript, and don't add it to `settings.json`.

**API-key → Bearer token exchange (do this first, before any other call).** The `sk_…` API key is NOT sent directly on data endpoints. It's exchanged for a short-lived JWT via one dedicated endpoint, and that JWT is then used as `Authorization: Bearer …` for everything else.

**Exchange endpoint:**

```
POST https://api.blanxer.com/api-key/check
Content-Type: application/json
User-Agent / Origin / Referer / Accept  ← required (see "CF" note below)
(no Authorization header — the api_key IS the credential)

{ "api_key": "sk_<24hexStoreId>........................" }
```

**⚠ Cloudflare gates this endpoint too.** As of 2026-07-20 the exchange returned `403 error code: 1010` from plain HTTP clients without browser headers. **Always send the full CF header set** (`User-Agent`, `Origin: https://app.blanxer.com`, `Referer: https://app.blanxer.com/`, `Accept: application/json`) on `/api-key/check` — same as every other mutating call. Earlier notes claiming this route was exempt were wrong; treat every request in this skill as CF-gated.

**Response** (200):

```json
{
  "success": true,
  "store": {
    "_id": "<store_id — same as chars 3..27 of the key>",
    "name": "...",
    "phone_number": "...",
    "sub_domain": "...",
    "custom_domain": "...",
    "owner": "..."
  },
  "token": "<JWT — use as Bearer for all subsequent calls>"
}
```

**Key format** — total 59 chars, must start with `sk_`. The 24 chars at positions 3..27 are the store's Mongo `_id`; the rest is a random tail. So the store_id is ALREADY encoded in the key — you can extract it as `apiKey.substring(3, 27)` without a network call, but always confirm against `store._id` in the exchange response.

**Server-side validation chain** (for reference, so you understand possible error shapes):

1. `validateApiKeyAndGetStoreId(api_key)` — format check (length 59, `sk_` prefix, chars 3..27 are a valid ObjectId).
2. Look up `ApiKey.findOne({ store: storeId, value: api_key })` — key must exist and belong to the store encoded in it.
3. `api_key.includes(String(isApiKey._id))` — the ApiKey document's own `_id` must also appear in the key (anti-forgery).
4. Load `Store`, then the owner `User`.
5. `getTokens(userData)` mints a JWT for the owner.

**After exchange**, use the token for every other endpoint including `GET /inventory/outlets/:store_id`, `POST /product/:store_id`, `POST /inventory/stock-in`, etc.:

```
Authorization: Bearer <token from /api-key/check>
```

`authRoleCheck` on those routes resolves the JWT → owner `user_id` → matching `StoreUser` for `store_id` → owner-level scope (all permissions, all outlets).

**Preflight order** (do NOT skip):

1. `POST /api-key/check` with the raw sk_ key **+ browser headers**. Expect 200 + `{store, token}`.
2. Keep `token` and `store._id` in Python variables for the rest of the session.
3. `GET /inventory/outlets/:store_id` with `Authorization: Bearer <token>` **+ browser headers** — expect 200 with `{outlets, allowed, inventory_roles, isOwner}`.
4. Match the outlet name against `allowed`.
5. Only then start the create+stock-in loop.

**Storage rules — read carefully so auto mode doesn't refuse the exchange:**

- **Never write the sk_ key or the JWT into**: `settings.json`, `~/.claude/` anywhere, git-tracked files, this skill's folder, permanent env-var files (`~/.zshrc`, `.env` committed to repo).
- **OK to write to** an ephemeral scratch dir like `/tmp/<something>/exchange.json` when a subprocess needs the token — that's expected for the direct-HTTP script. Auto mode should allow this; if it blocks, use the in-memory pattern below instead.
- **Best pattern — no disk writes at all.** Pass the key via env var into a single Python process that does exchange → all the calls → exits. Nothing ever hits the filesystem:

```python
import json, urllib.request, os
BASE, UA = "https://api.blanxer.com", "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36"
CF = {"User-Agent": UA, "Origin": "https://app.blanxer.com", "Referer": "https://app.blanxer.com/"}
api_key = os.environ["BLANXER_API_KEY"]

# Exchange (needs CF headers now — Cloudflare gates this route too)
req = urllib.request.Request(
    f"{BASE}/api-key/check",
    data=json.dumps({"api_key": api_key}).encode(),
    headers={"Content-Type": "application/json", "Accept": "application/json", **CF},
    method="POST",
)
r = json.loads(urllib.request.urlopen(req, timeout=30).read())
token = r["token"]
store_id = r["store"]["_id"]
# ... use token + store_id for all subsequent calls, then exit
```

Invocation: `BLANXER_API_KEY='sk_...' python3 /path/to/script.py` — the key stays in the process environment, never touches disk.

**Failure modes specific to API-key auth:**

- Exchange returns 4xx: the key is malformed (wrong length / missing `sk_` / bad ObjectId in chars 3..27) OR revoked (no matching `ApiKey` doc). Surface the response body and stop.
- Exchange succeeds but subsequent Bearer calls 401: the minted JWT has expired. Just re-exchange — the sk_ key itself doesn't expire.
- Attempting to send the sk_ key directly as `Authorization: Bearer` (or any other header) against data endpoints returns `401 {"message":"Forbidden 🚫🚫"}`. This is the wrong flow — always exchange first.

## End-to-end workflow

Follow these steps in order. Don't skip the dry-run summary (step 4) — it catches column-mapping mistakes before they become 40 garbage products in production.

### 1. Read and parse the source (CSV *or* paired images)

**Source A — CSV/Excel**

Use the file tools (`Read`, `Glob`) to find and parse the CSV. Build a per-row record with at minimum: `name`, `qty`, `costRate`, `sellingRate`. Skip header and total rows (rows where the quantity field isn't a positive integer).

If the CSV uses different column names than the bill format, detect them by header keywords. Common variants:

- **Name**: `Product Name`, `Name`, `Item`, `Description`
- **Quantity**: `Quantity (pieces)`, `Quantity`, `Qty`, `Pieces`, `Units`
- **Cost rate**: `Cost Rate (Rs.)`, `Cost Rate`, `Cost Price`, `Cost`, `Buy Price`, `Wholesale`
- **Selling rate**: `Selling Rate (Rs.)`, `Selling Rate`, `Selling Price`, `Price`, `MRP`, `Retail`

If you can't confidently match a column, ask the user — don't guess.

**Source B — paired bill images (printed invoice + handwritten notebook)**

the user's usual workflow is to hand you a folder like `~/Downloads/<DDMMM Entry>/Bill N/` containing:

- A **printed "BILL FORM" / invoice** (Sangam-style pad, printed in blue, dated in the header) — this is the **cost price** side. Each row has `SN | Qty (Npc) | Rate (cost) | Amount`. The product name is written on row 1 (typically `"sall set"` or similar) and rows below use ditto marks (`" u u "`).
- A **handwritten notebook page** with the same row count — this is the **selling price** side. Columns are usually `SN | pieces | rate` with no product name.

**Matching procedure (do this before any upload):**

1. Convert `.HEIC` files with `sips -s format jpeg -Z 2400 <file> --out <out>.jpg` before Reading (the Read tool won't decode HEIC directly).
2. Read both images. Extract each row as `{sn, qty, cost, selling}`.
3. **Reconcile row-by-row on `qty`** — the piece count on the printed bill must match the piece count on the notebook for the same SN. If any row doesn't line up, stop and ask (numbering may be scrambled — see the "circled corrections" note below).
4. **Verify the cost-side grand total** against the printed bill's `TOTAL` box. This is a cheap sanity check that OCR read all rates correctly.
5. Watch for **circled corrections / arrow notations on the notebook** (e.g. `3800 → 20`, encircled `-1`, encircled `20`). the user uses these as adjustments or lot markers — do NOT silently apply them as price edits or drop them. Surface every circled/arrow'd row in the dry-run summary and ask what each means.
6. **Product naming:** default format is `<SN>. <D/M> <name>` (number first, then day/month with **no year**, then name). Example: `1. 13/7 sall set`, `22. 12/7 sall set`. Where:
   - `<SN>` is the row's serial number from the printed bill. Do NOT zero-pad unless the user asks — the user prefers plain `1.`, `2.`, …, `23.`.
   - `<D/M>` is day/month only, taken from the bill header (e.g. `13/7`, `12/7`, `11/7`). Drop the year.
   - `<name>` is whatever's written on the first row of the printed bill (`sall set`, etc.). Rows with ditto marks inherit this name. If a row has a different explicit name, use that.
   - If the user asks for a different order or padding, honor it — but this is the sticky default from prior sessions.
7. Present the fully-extracted table (SN, qty, cost, selling, ambiguity flags, and the constructed product name) and **wait for explicit confirmation before proceeding to step 2**.

### 2. Discover store_id and outlet_id via the API key

Exchange the `sk_` key for a JWT, then read the outlets list. The store_id comes back in the exchange response (and is also encoded in the key's chars 3..27).

```python
import json, urllib.request, urllib.parse

BASE = "https://api.blanxer.com"
UA = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36"

# 1) Exchange sk_ → JWT
ex = json.loads(urllib.request.urlopen(urllib.request.Request(
    f"{BASE}/api-key/check",
    data=json.dumps({"api_key": api_key}).encode(),
    headers={"Content-Type": "application/json"}, method="POST",
)).read())
token, store_id = ex["token"], ex["store"]["_id"]

# 2) Fetch outlets
req = urllib.request.Request(
    f"{BASE}/inventory/outlets/{store_id}",
    headers={"Authorization": f"Bearer {token}",
             "User-Agent": UA, "Origin": "https://app.blanxer.com", "Referer": "https://app.blanxer.com/"})
body = json.loads(urllib.request.urlopen(req).read())
```

The response has four fields: `outlets`, `allowed`, `inventory_roles`, `isOwner` (full shape in `references/api.md`). Use them like this:

- **Match against `allowed`, not `outlets`.** `allowed` is the list scoped to the current user. Matching an outlet that isn't in `allowed` will 403 on stock-in.
- Name match is case-insensitive, ignoring whitespace. If multiple match or none match, list options and ask.
- **Skip the synthetic `{_id: "all", name: "All Outlets"}` entry** — it's not a real outlet and can't accept stock-in. Fall back to `outlets` (by name) to resolve which real `_id` to use if the user says "all outlets".
- **Verify `inventory_roles` includes `"stock_in"`** before running the loop. If it doesn't, tell the user their role can't add stock and stop.
- `isOwner: true` is a shortcut meaning `allowed` covers every real outlet; matching logic is the same.

Don't hardcode IDs across runs — different stores and outlets exist. The IDs from the previous Example Store session (`store=507f1f77bcf86cd799439011`, `outlet=507f1f77bcf86cd799439012`) are example values, not constants.

### 3. Confirm the plan with the user

Show a one-line preview before running anything: count of products, outlet name, channel, delay between products, and any rows you skipped. Example:

> About to upload **43 products** to outlet Main Branch** on channel **POS**, with a **3-second gap** between products. Estimated time ~2.5 minutes. Skipped 1 row (totals). Proceed?

Wait for explicit confirmation. The user often wants a small delay (1–5 sec) to avoid hammering the API; default to 3 seconds if unspecified.

### 3.5. Upload images (Website / All channels only)

Skip if `channel == 3` (POS-only). For Website (`2`) or All (`1`):

**Per product**, for each image in the user's per-row image mapping:

```
POST /product/{store_id}/file            (multipart, CF browser headers)
Content-Type: multipart/form-data
Fields: file=<image binary>, upload_purpose=product_image, source_hash=<sha-256 hex of the original photo> (optional)
```

Response includes `file.file_url` — an S3 URL. Collect these per product; the **first URL becomes the primary/thumbnail** in `image_urls[]`, so order matters.

- **Cropping**: before uploading, decide the per-image approach (already agreed in prerequisites step 7). If auto-cropping, use `sips -c <H> <W> <input> --out <output>` for square (macOS) or Pillow (`ImageOps.fit(img, (w, h))`) for arbitrary ratios. Feed the cropped file to the upload, not the original.
- **Fail-soft**: if one image fails, keep the URLs that succeeded and continue to product create rather than aborting the whole row. Log the row/filename so the user can retry: upload again through `POST /product/{store_id}/file` and add the URL to the product's `image_urls` with the general-info edit. **Never use `POST /product/{store_id}/{product_id}/file`**: that is the storefront's public route for customer uploads (saved as a customer upload, hidden from Media, and not attached to the product).
- **Parallelism**: image uploads are the slow part. If you're batching 40+ products with images, upload in parallel (5–10 at a time) — the create step below is still sequential.

For POS-only channel this step is entirely skipped; product cards in the POS UI work off name/barcode alone.

### 3.6. Categories — optional, run before product create

**Only engage if the user asks for categorization or the source file has a category column.** Otherwise send `categories: []` on every product create and move on. Don't proactively ask "what category?" for a plain CSV that has no category hint.

**Categories are subdocs on the Store**, not a separate collection. So all lookup is client-side:

1. **Fetch once, cache for the whole batch.** `GET /store/{store_id}` → keep `.categories[]` in memory. Do **not** refetch per product — 41 products would mean 41 wasted GETs.
2. **Match logic** (case-insensitive, whitespace-trimmed on `name`):
   - Exactly one name match → use its `_id`.
   - Multiple same-name matches → list them (name + slug + \_id) and ask which.
   - No match → ask: *"No category 'Snacks' exists. Create it, pick an existing one, or skip categories?"* **Never auto-create** — a typo makes a permanent duplicate category on the storefront.
3. **On confirmed create** → `POST /store/{store_id}/add_category` with `{name}` (only field that matters — `slug` auto-generates). Capture the returned `category._id` **and append it to your in-memory `.categories[]` cache** so later products in the same batch reuse it instead of triggering another create call.
4. Pass the resolved id(s) into the product-create body: `categories: ["<cat_id>", ...]`.

**⚠ The API does not validate category ids.** `POST /product/{store_id}` silently stores unknown ids as dangling references — a typo won't error, it'll just leave a broken chip on the product page. Only send ids that came from the fetched-or-just-created cache; never invent one.

**Role**: create/update needs owner/manager; a non-owner/manager should pick an existing category or skip. **CF**: `add_category` is a POST → include the browser browser headers.

This step can also fire **after** an upload (assigning categories to already-created products) via `POST /product/{store_id}/{product_id}` update — but the cleanest path for a fresh batch is to resolve the category before the create loop and include it in the body.

### 3.7. Supplier — optional, run before stock-in

**Only engage this flow if the user mentions a supplier / vendor / invoice / bill-from, or the source file has a supplier column. Otherwise skip silently and leave `reference_number` empty on stock-in.** Never proactively ask "which supplier" for a plain CSV that has no supplier hint.

When supplier context exists:

1. **Search first**: `GET /pos-finance/suppliers/{store_id}?q=<name>` (works for any store user).
2. **Match logic:**
   - Exactly one strong match → confirm with the user: *"Found supplier 'ABC Traders' — use this? (yes / pick another / create new)"*.
   - Multiple matches → list them (name + phone) and ask which one.
   - No match → ask: *"No supplier named 'ABC Traders' exists. Create it, pick an existing one, or skip supplier for this upload?"*
3. **Create only on explicit confirmation**: `POST /pos-finance/suppliers/{store_id}` with at least `name` (**owner/manager only** — non-owner/manager users must pick existing or skip). Never auto-create; a typo would spawn a duplicate vendor. Capture the returned `_id`.
4. **Never block the upload on supplier.** If the user declines, is unsure, or lacks the role to create, proceed with no supplier — stock-in still works fine.

**⚠ How the chosen supplier is actually applied.**

**`POST /inventory/stock-in` and `/inventory/bulk-stock-in` accept a `supplier` id** (top-level, optional, one supplier per stock-in run — "one run is one delivery from one supplier"). It's written to `Batch.supplier`, a real ObjectId ref, which `GET /inventory/batch/{store_id}?supplier=<id>` filters on and populates with the supplier's name.

```json
{ "store_id": "...", "outlet_id": "...", "supplier": "<supplier _id>", "reference_number": "INV-4471", "items": [...] }
```

- **Pass `supplier` — not `supplier_ref`.** `supplier_ref` is not a field on the `Batch` model, so mongoose has always dropped it silently. Any older recipe that stuffed the supplier name into `reference_number` was only ever writing free text.
- `reference_number` is still worth sending for the **invoice/bill number** (max 320 chars). It lands on the stock-movement log and is searchable there.
- **The bill is posted for you.** With `supplier` set, the same transaction adds quantity × cost to what the store owes them (`supplier_entries` in the reply). **Never post the same delivery again with `/pos-finance/supplier-entry`**: the store would owe it twice.
- **Paid on delivery?** Add `paid_amount`, plus `payment_method: "BANK"` with `bank_account`, or `"CASH"` (owner / manager only). Ask which account; don't pick one.
- **Sent back to the supplier:** `POST /inventory/write-off` with `subtype: "PURCHASE_RETURN"` and `supplier`. It takes the stock off and lowers what is owed.

Tell the user both effects before you run it: the stock is linked to the supplier, and the bill goes on their account. If the bill is already in Blanxer, leave `supplier` out.

### 4. Run the upload loop (direct HTTP via API key)

Fire `scripts/upload_direct_http.py` with `BLANXER_API_KEY`, `BLANXER_OUTLET_ID`, `BLANXER_CSV`, and optional channel/delay/tag/supplier/cost-confirm overrides (`BLANXER_SUPPLIER` attaches the supplier to every batch the run creates, `BLANXER_REFERENCE` records the invoice number). It handles the `sk_ → JWT` exchange, sets the Cloudflare browser headers, loops create + stock-in per row with a configurable delay, and auto-generates the barcode PDF at the end.

For each product, include `image_urls: [<url1>, <url2>, ...]` (from step 3.5) in the create-product body. For POS-only uploads, `image_urls: []` is fine.

The script is the source of truth for payload shape. If you need to inline a smaller version for any reason, use these payloads exactly:

**Create product** — `POST https://api.blanxer.com/product/{store_id}`

```json
{
  "name": "<from CSV>",
  "channel": 3,
  "price": <selling rate>,
  "compare_at_price": 0,
  "cost_per_item": <cost rate from CSV — never 0, never the selling price>,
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

`tags` is stored verbatim from this body — fill it here rather than editing after create. See "Product tags" below for the vocabulary.

Channel mapping: `1=All`, `2=Website`, `3=POS`. Response on success: `{success: true, product: {_id: "...", ...}}`. Keep `_id` for step two.

**Stock in** — `POST https://api.blanxer.com/inventory/stock-in`

```json
{
  "store_id": "<discovered>",
  "outlet_id": "<discovered>",
  "reference_number": "<see step 3.7 — supplier descriptor, e.g. 'ABC Traders / INV-4471', else empty>",
  "items": [{
    "product_id": "<_id from create response>",
    "variant_id": "",
    "quantity": <from CSV>,
    "cost_price": <cost rate from CSV>,
    "bin_location": ""
  }]
}
```

Both calls require `Authorization: Bearer <token from /api-key/check>` and `Content-Type: application/json`, plus the Cloudflare browser headers.

**⚠ Cloudflare gotcha (confirmed on 2026-07-20 against `api.blanxer.com v2.2`):** Requests from a plain HTTP client (curl, requests, urllib) get blocked with **`403` and body `error code: 1010`** — Cloudflare's browser-fingerprint challenge, not a Blanxer auth error. **Send the browser headers on EVERY request** — POST, DELETE, and GET alike, including the `POST /api-key/check` exchange. Empirical rule: it's cheaper to always add them than to remember which routes are gated.

**Fix**: always send these headers on every mutating request (create product, stock-in, delete, etc.):

```
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36
Origin: https://app.blanxer.com
Referer: https://app.blanxer.com/
Accept: application/json, text/plain, */*
Accept-Language: en-US,en;q=0.9
```

If you see `403 error code: 1010`, don't retry-loop and don't fall back to fewer products — add the headers above. Also note the `code=403` from Blanxer's own layer is not the same shape (it returns JSON error messages, e.g. `{"message": "..."}`), so distinguishing is easy: `error code: 1010` = Cloudflare; anything else at 4xx = Blanxer app-level.

**⚠ Advanced-inventory stores:** when `use_advanced_inventory` is ON, the `quantity` field in the create-product payload is **ignored** — the product is created with `quantity: 0` and empty `inventory_summary`. Stock only enters via `POST /inventory/stock-in`. the user's Example Store store is in advanced-inventory mode as of 2026-07-20, so the two-step create-then-stock-in flow described above is required, not optional. If a store isn't in advanced mode yet: `POST /inventory/enable` (owner only) turns it on once.

### Category endpoints (create + assign)

Categories are **subdocuments on the Store** (`store.service.ts:205`), not a separate collection. So the flow is: create the category, capture the returned `_id`, then write that id into each product's `categories[]` via the general-info edit endpoint.

**Step 1 — create a category.** `POST /store/{store_id}/add_category` — auth: owner/manager (`store.routes.ts:103`).

```json
{
  "name": "Snacks",          // only field that matters — slug auto-generates
  "parent": "",              // optional parent category _id
  "image": "",               // optional
  "seo_title": "",
  "seo_description": "",
  "seo_image": "",
  "hide_on_product": false
}
```

Response — grab `category._id`:

```json
{
  "success": true,
  "category": {
    "_id": "68f...abc",        // ← use this id on products
    "name": "Snacks",
    "slug": "snacks",          // auto-generated; if duplicate or literal "new-arrivals",
                               //   a -a1b2 suffix is appended
    "order": 999, "views": 0,
    "seo_title": "", "seo_description": "", "seo_image": "",
    "hide_on_product": false
  }
}
```

- **No server-side dedup**: sending the same `name` twice creates two categories with different slugs. Always fetch `GET /store/{store_id}` first, scan `.categories[]` for a case-insensitive name match, and reuse the existing `_id` if it exists.
- **Rename / edit later**: `POST /store/{store_id}/update_category/{cat_id}` (same body shape).

**Step 2 — assign the category to each product.** Use handler #1 in the "Product-edit endpoints" section below: `POST /product/general/{store_id}/{product_id}` — `categories` is a **string array of category ids**.

```json
{
  "name": "<existing name>",           // required — resend current values
  "slug": "<existing slug>",           // required, min 4
  "description": "<existing desc>",    // required
  "categories": ["68f...abc"],         // ← the new category id(s); FULL REPLACE of the list
  "channel": 1,
  "image_urls": [ ...existing... ]     // resend so they aren't wiped
}
```

**Two gotchas that will bite you:**

- **`categories` is a replace, not an append.** To add a new category while keeping existing ones, first `GET /product/{store_id}/{product_id}` → read current `categories[]` → send `[...currentIds, newId]`. Sending just `[newId]` will drop every previously-assigned category on that product.
- **No server-side validation of category ids.** A typo or unknown id is stored as a dangling reference — no error at write time, but the storefront shows a broken chip on the product and category filters silently miss it. Only send ids that came from the create response or from `GET /store` — never invent one.

**Typical flow for a batch categorization pass:**

```
1. GET  /store/{store_id}
        → scan .categories[] for existing name matches (case-insensitive, whitespace-trimmed)

2. POST /store/{store_id}/add_category  {name, ...}
        → capture category._id  (skip if the name already exists — reuse the existing id)

3. for each product to categorize:
     GET  /product/{store_id}/{product_id}
          → read current name / slug / description / image_urls / categories
     POST /product/general/{store_id}/{product_id}
          {name, slug, description, image_urls, channel,
           categories: [...currentCategoryIds, newCategoryId]}
```

**Cache tip for large batches**: fetch `GET /store` **once** at the start and keep `.categories[]` in memory for the entire pass. Every category create appends to that in-memory list too so subsequent lookups reuse the id instead of hitting the network. 74 products doing 74 separate `GET /store` calls is 74 wasted round trips.

### Product-edit endpoints (4 single-product handlers, not one)

**Editing more than a couple of products? Skip this section and use `POST /product/{store_id}/bulk_update`** (see "Bulk endpoints" below) — it patches up to 500 products in one call, writes only the fields you name, and can't wipe anything by omission. These four handlers are for a single product, or for the few fields `bulk_update` deliberately refuses (quantity, slug, image lists, variant create/delete).

There's **no single "update product"** route. Editing one existing product is split across four handlers in `product.routes.ts`. Send the payload to the one that matches what you're changing — sending fields to the wrong handler is silently ignored.

**1. `POST /product/general/{store_id}/{product_id}`** — general info + top-level images. (`edit-product-general-information.ts`, auth: owner/manager)

```json
{
  "name": "...",                          // required, max 2000
  "slug": "...",                          // required, min 4 (slugified server-side; unique per store)
  "description": "...",                   // required
  "long_description": "",                 // optional BUT defaults to "" — omit it and the existing long description is WIPED; always resend it
  "categories": ["<cat_id>"],             // string[] of category ids (unknown ids stored silently — see category note above)
  "brand": "<brand_id>",                  // optional, must belong to store
  "channel": 1,                           // 1=All, 2=Website, 3=POS
  "image_urls": ["https://.../x.webp"]    // full S3 URLs; index 0 = primary/thumbnail
}
```

**Handler #1 is a full write of every field above.** To change only the photos, first `GET /product/{store_id}/{product_id}` and resend `name`, `slug`, `description`, `long_description`, `categories` (ids), `brand` (id, if set) and `channel` unchanged with the new `image_urls`. Optional `image_alts: string[]` (aligned with `image_urls`): leave it out and each kept photo keeps its alt by URL; send it when you replace a photo and want the old alt on the new one. On a bundle offer's product the photos (first 8) also become the offer's `bundle.images`, and a description of 500 characters or fewer becomes the offer's description.

**2. `POST /product/variant_inventory/{store_id}/{product_id}`** — variants + inventory + pricing. (`edit-product-variant-inventory.ts`, auth: owner/manager)

```json
{
  "continue_selling": true,
  "price": 0, "compare_at_price": 0, "cost_per_item": 0,
  "weight": 0, "quantity": 0,
  "expected_quantity": 0,                 // the stock you READ before this edit (see below)
  "sku": "", "exim_code": "",             // exim_code = HS code
  "color_name": "", "size_name": "",
  "colors": [], "sizes": [],
  "image_urls": [...],                    // base image_urls are also settable here
  "variants": [
    {
      "_id": "<existing variant _id>",    // OMIT to create a new variant
      "option_name": "Red/L",             // EXACTLY "<colour>/<size>" from colors/sizes — no spaces round "/" (see below)
      "price": 0, "compare_at_price": 0, "cost_per_item": 0,
      "quantity": 0, "expected_quantity": 0,   // the variant's stock as you READ it
      "weight": 0,
      "sku": "", "exim_code": "", "alt_barcode": "",
      "image_url": "https://.../variant.webp"   // per-variant image (single URL, NOT an array)
    }
  ],
  "confirm": ["REMOVE_STOCKED_VARIANTS"]  // only when resending after a 409 (see below)
}
```

**`cost_per_item` here is the product's Cost Price (the suggestion for new stock).** On an advanced-inventory store, changing it does **not** change any batch's cost or past profit. If the old cost was wrong, also correct the batches (see "Cost price: product vs batch"), with the user's OK.

**Always send the complete payload, every field and every variant with its `_id`, plus `expected_quantity` next to each quantity.** That is safe on every backend. What changed on 2026-10-18 (blanxer-backend `test/inventory-rules`, rules in its `docs/inventory-rules.md`), and what the older backend still does until that ships:

| | Backend before 2026-10-18 | Backend from 2026-10-18 |
|---|---|---|
| A field you leave out | **defaulted**: `quantity` → 0, `variants` → `[]` (deletes every variant), `alt_barcode` / `exim_code` → `''` | left as it is |
| Stock on a simple store | `quantity` is **set** as sent: a sale made between your read and your write is undone | with `expected_quantity` (the number you read), stock moves by `quantity − expected_quantity`, so that sale is kept; without it, set as sent |
| Matching variants | by `option_name` first, then `_id` (a rename chain can delete a variant) | by `_id`, then by name only for rows without one |
| A stocked variant left out | `$pull`ed, its batches orphaned (unsellable but still counted) | **409** `needs_confirmation` `REMOVE_STOCKED_VARIANTS`: nothing is saved; on the user's yes, resend with `"confirm": ["REMOVE_STOCKED_VARIANTS"]` and its stock is written off, then it goes |
| Options added to a product holding stock with no option | that stock becomes unsellable | **409** `STOCK_WITHOUT_OPTION`, same yes / `confirm` loop |

- **Variant names must be exactly `<colour>/<size>`, spelled as in `colors` / `sizes`** (just the value when the product has only one of the two lists; for a colour stored as `Pink:#hex` use `Pink`). The storefront builds the shopper's pick as that exact string and finds the variant's price, photo, stock and id by `option_name ===` it; its Size buttons are the sizes some variant of the chosen colour is named with. `"Pink / 4 yrs"` (spaces) is stored as sent and breaks the product on the website: the colours show, the **Size row is empty**, and add-to-cart carries no variant (Rimjhim, 2026-10-28). Every value a variant uses must be in `colors` / `sizes`, and a list no variant uses must be empty (a stray `sizes: ["Black"]` on a colour-only product makes the storefront look for `Black/Black`). Colours with a swatch are stored `Name:#hex` (the storefront splits on the first `:`), not `Name|#hex`. To repair a product, resend it through this handler with every variant's `_id` and the corrected `option_name` — the `_id` keeps its stock, batches and barcode. `scripts/fix_variant_names.py` finds and repairs these store-wide (dry run first, `--apply` to save).
- No match / no `_id` → **creates** a new variant (barcode auto-assigned as `product.barcode + 3-digit suffix`; cap 500 per product).
- A variant product's own `quantity` is the sum of its variants on the new backend; don't send a separate number for it.
- **409 handling:** the answer is `{ "message": "...", "needs_confirmation": { "code", "action", "details" } }`. Show the message to the user, ask, and only on a yes resend the same request with `confirm: [code]` (codes add up if a second question follows). Never confirm on the user's behalf.

**3. `POST /product/custom_fields/{store_id}/{product_id}`** — **tags**, custom fields, similar products, release date. This is the *only* edit route that writes `tags`. Body (`edit-product-custom-fields.ts`):

```json
{
  "tags": ["coming_soon", "seller:acme", "color:red"],
  "custom_fields": [],
  "similar_products": [],
  "release_date": "2026-09-01T00:00:00.000Z"
}
```

**⚠ Full replace, not a patch — the biggest trap on this route.** `tags`, `custom_fields` and `similar_products` all have a zod `.default([])`. Omit any one of them and the handler writes an **empty array** over what was there. Sending only `{"tags": [...]}` silently destroys the product's custom fields and similar-product links. Always `GET /product/{store_id}/{product_id}` first, then send all three back merged. (`release_date` is the exception — it's `?? undefined`, so omitting it preserves the stored value.)

The handler also recomputes `search_key` from name + categories + colors + sizes + tags, and clears the store cache.

**4. `POST /product/status_metadata/{store_id}/{product_id}`** — status + SEO/meta only: `status`, `seo_title`, `seo_description`, `seo_image`, `desc_page`. **It does NOT accept `tags` or `release_date`** — those are silently dropped by zod. Use handler #3 for tags.

**Two things to watch on updates:**

- **Advanced-inventory stores (`use_advanced_inventory` + `website_outlet`):** the `quantity` and `variants[].quantity` fields on handler #2 are **ignored** — the batch ledger owns stock. Adjust via `POST /inventory/stock-in` / `write-off` / `transfer-stock` / `adjust-batch` instead. On non-advanced stores these fields *are* the stock: set as sent, or moved by `quantity − expected_quantity` when you send `expected_quantity` (new backend, see the table above).
- **SKU uniqueness is store-wide** (base SKU + every variant SKU). A collision throws `SKU already in use: …`. Same rule that applies on create.

**Images on update — upload first, then reference.** You can't attach raw files to the update handlers. Multipart upload each new image via `POST /product/{store_id}/file`, then pass the returned `file_url` into `image_urls[]` on handler #1 or `image_url` on individual variants on handler #2. Raster inputs (JPG/PNG/HEIC) come back as `...product_image-….webp` (server-side WebP q95).

**Not exposed as edit routes** (verified 2026-07 on prod, all return 404 — these are common wrong guesses):

- `PUT /product/{store_id}/{product_id}`
- `PATCH /product/{store_id}/{product_id}`
- `POST /product/{store_id}/{product_id}` (the exact create path with a `_id` appended)
- `POST /product/edit/{store_id}/{product_id}`
- `POST /product/{store_id}/edit/{product_id}`
- `POST /product/update/{store_id}/{product_id}`
- `POST /product/{store_id}/{product_id}/edit`

Use one of the four handlers above.

**⚠ Product delete** (for cleaning test products or accidental uploads):

```
DELETE https://api.blanxer.com/product/{store_id}/{product_id}
Authorization: Bearer <token>
+ the Cloudflare browser headers above
```

Response: `200 {"success": true}`. Only DELETE with the full `/product/{store_id}/{product_id}` path works — variants like `/product/{id}` or `/product/delete/{id}` return 404 or 500. Role required: **owner** (not manager).

**Stock still in the product's batches (advanced stores).** On the backend from 2026-10-18 the delete (single, and `bulk_delete`) answers **409** `needs_confirmation` `WRITE_OFF_STOCK` ("X (5) still has stock. Delete and write that stock off?") and deletes nothing. Ask the user; on a yes resend with `?confirm=WRITE_OFF_STOCK` (single `DELETE`) or `"confirm": ["WRITE_OFF_STOCK"]` in the `bulk_delete` body: the backend writes the stock off (`SYSTEM_FIX`, "Product deleted") through the ledger, then deletes.

**On the older backend the delete does NOT cascade inventory**: batches, ledger rows and `inventory_summary` stay behind as orphaned stock (totals, inventory value and outlet on-hand stay inflated). The manual recipe works on both, so use it when you can't tell which backend is live:

1. `GET /inventory/batch/{store_id}?product={id}&hasStock=true&per_page=100` → collect batches; group by `outlet`; sum `quantity`. If `meta.total = 0`, skip to step 3.
2. **One `POST /inventory/write-off` per distinct outlet** (scoped `outlet_id + batches[]`), `subtype: "SYSTEM_FIX"`, the exact per-batch remaining quantity, and a `client_request_id`.
3. `DELETE /product/{store_id}/{product_id}`.

Write off first, then delete: the other way round leaves `inventory_summary` stale. Full recipe with payload shapes is in `references/api.md` under "Deleting a product cleanly".

**Required create-product body fields:** `name`, `description`, `continue_selling` — everything else has a server default. Keep `description: ""` if the user hasn't provided one (server accepts empty string).

**Universal limits (apply on every plan):**
- **500 variants per product** (hard cap for everyone).
- **SKU uniqueness within the store** (base SKU + variant SKUs).

**Plan-tier gates (checked upfront in step 0 — see next section):**
- **No paid plan** (`store.plan` empty/undefined) → hard cap of **15 products total**, no `bulk_add`, no SMS, no Excel export.
- **Any of the 5 paid plans** (`pos`, `basic`, `premium`, `platinum`, `plus`) → unlimited products, `bulk_add` allowed, SMS/export unlocked.

### Bulk endpoints — use these instead of looping (added 2026-09/10)

The backend grew a set of routes built specifically for agents that would otherwise loop single-record endpoints. **Reach for these first whenever a change touches more than a handful of records.** Backend's own reference: `docs/BULK_ENDPOINTS.md` in `gigbig_backend`.

**⚠ One rate limit governs all of them: 30 requests per minute per store**, a single bucket shared across every bulk route below (`core/middlewares/bulkGuard.ts`). Over it you get `429 {"message": "Too many bulk requests for this store. Please wait a minute and try again."}` plus `RateLimit-*` headers. That budget is per store, not per IP, so a second agent working the same store draws from the same 30. Space bulk calls ~2s apart and you'll never see it.

**JSON bodies are capped at 1 MB**, which bites before the item cap does: 500 products × a 2 KB description is already over. Chunk to 50–100 items when sending long copy, 500 otherwise.

#### `POST /product/{store_id}/bulk_update` — field-level edits, 1–500 products

The one to know. **A true partial patch**: only keys present in `set` are written, nothing is defaulted, so an omitted field is never zeroed — the opposite of the single-product `custom_fields` and `variant_inventory` handlers. Owner/manager.

```json
{
  "updates": [
    {
      "product_id": "<24-hex>",
      "set": {
        "name": "…", "channel": 1, "status": "Active",
        "categories": ["<cat id>"], "add_categories": [], "remove_categories": [],
        "brand": "<brand id>", "tags": ["seller:acme"],
        "price": 0, "compare_at_price": 0, "cost_per_item": 0, "weight": 0,
        "sku": "…", "continue_selling": true,
        "seo_title": "", "seo_description": "", "seo_image": "https://…",
        "description": "<p>HTML</p>", "long_description": "<p>HTML</p>"
      },
      "variants": [
        { "variant_id": "<24-hex>", "set": { "price": 0, "compare_at_price": 0, "cost_per_item": 0, "sku": "", "weight": 0, "alt_barcode": "" } }
      ]
    }
  ]
}
```

Response: `{success, requested, updated, results: [{product_id, ok, error?}]}` — `updated` counts products actually modified, so resending identical values returns `ok: true` with `updated: 0`. Validation is per item: a bad item is reported in `results` and the rest still write.

Rules worth knowing before you build a payload:

- **Quantity is not editable here** (`quantity` fails the item as an unsupported field). Stock moves through stock-in / write-off / adjust-batch, or `/variant_inventory` on simple-inventory stores.
- **`slug` is not editable here either** — it's the product URL, and a bulk slug change would break every indexed link at once.
- A product may appear **once per request**; two items for the same product race inside one `bulkWrite`. Merge the edits.
- Category ids must already exist in `store.categories`; brand must belong to the store.
- **SKU uniqueness is store-wide**, and a SKU currently held by another product is refused *even if that product gives it up in the same request* — swap SKUs across two calls.
- `search_key` is rebuilt when name, categories or tags change. Description and SEO fields never feed it.
- `description` / `long_description` are stored as sent — raw HTML, no sanitising.

Cost is flat regardless of batch size: 1 store read, 1 product read, ≤1 brand read, ≤1 SKU read, 1 `bulkWrite`, 1 cache clear. That's why it beats the loop by a wide margin.

#### The rest of the bulk surface

| Route | Cap | Roles | Notes |
|---|---|---|---|
| `POST /product/{store_id}/bulk_status` | 2000 ids | owner, manager | `{product_ids: [...], status: "Active"\|"Draft"\|"Archived"}`. Malformed ids are dropped, not fatal. Returns `{success, updated}`. |
| `POST /product/{store_id}/bulk_delete` | — | owner, manager | From 2026-10-18: a product with stock answers 409 `WRITE_OFF_STOCK`; on the user's yes resend with `"confirm": ["WRITE_OFF_STOCK"]` (stock written off, then deleted). Older backend: no cascade, write off first (see the delete recipe above). |
| `POST /product/{store_id}/bulk_add` (CSV) | 3000 rows | owner, manager + premium **or POS** plan | Barcode range reserved atomically; rows whose SKU already exists or repeats in the file come back in `rejected` with `reject_reason`. |
| `POST /product/{store_id}/bulk_edit` (CSV) | **3000 rows** (was 500) | owner, manager | Multipart, so the 1 MB JSON cap doesn't apply. |
| `POST /store/{store_id}/categories/bulk_seo` | 500 | owner, manager | SEO fields only; any other key fails that item. |
| `POST /customers/bulk_create/{store_id}` | 1000 | any store role | Existing phones are **skipped, never overwritten**; reasons come back in `skipped[]`. |
| `POST /order/{store_id}/bulk_label` | 500 ids | owner, manager, csr | `{order_ids, labels, mode: "set"\|"add"\|"remove"}`. `set`/`add` keep only names defined in `store.order_labels`; the rest return in `ignored_labels`. |
| `POST /order/{store_id}/bulk_status` | — | owner, manager, csr | Group1/Group2 rule still applies (see Orders). |
| `POST /order/{store_id}/delete_bulk` | — | owner, manager | Now backs the full order docs up to S3 **before** deleting, and deletes nothing if that upload fails. |
| `POST /inventory/bulk-stock-in` | 1000 items | any role + `stock_in` | Store id in the **body**, not the URL. |

**`x-store-id` must match the store in the URL** (or, for inventory, the body) on every bulk route — a mismatch is refused with `400 You are not allowed to perform this action`.

#### `GET /product/{store_id}/seo_audit` — find what to fix before you bulk-fix it

Any store role, no query params. One pass over the catalogue returning per product: `seo_title`, `seo_description`, `seo_image`, `description_text_length` / `long_description_text_length` (visible text — tags stripped, entities counted as one char), `image_count`, `first_image`, `has_desc_page`, `variant_count`, plus status/channel/price. The description HTML itself is measured but never returned, so the response stays small. Feed the gaps straight into `bulk_update` (products) and `categories/bulk_seo` (categories).

### Product tags (special/custom tags)

Tags are a plain `[String]` array on the product (`product.ts` → `tags: {type: [String], default: []}`). Blanxer overloads them as **feature flags and filter facets** — a tag is not decorative, it changes storefront and admin behaviour. Treat the tag string as an exact, case-sensitive token.

**The tag vocabulary** (source of truth: the dashboard's own tag-docs modal, `add_product/ui/AddCustomField.tsx` → `tagGroups`):

| Tag | Group | Effect |
|---|---|---|
| `coming_soon` | Product display | Shows a "Coming Soon" label and disables Add-to-Cart on grid + detail page. |
| `no_price` | Product display | Hides price, compare price and discount badges everywhere. |
| `show_color_chips` | Product display | Shows colour chip dots on product cards. Needs colour variants with hex codes and "Show color preview" enabled. |
| `team_order` | Ordering | Enables team/group ordering mode on the product detail page. |
| `main` | Ordering | Product sorts first when auto-sort is active. |
| `rd_<Label>_<Link>` | Redirect | Adds a redirect button on the product page. `+` stands in for a space — e.g. `rd_Buy+Now_https://example.com`. |
| `ard_<Label>_<Link>` | Redirect | Same format, rendered as the secondary/alternate button style. |
| `<key>:<value>` | Filtering | Faceted storefront filter, grouped by key — `color:red`, `size:large`, `brand:nike`. |
| `seller:<name>` | Filtering | Assigns the product to a seller/vendor; powers the searchable Seller filter on the admin Products page. Not a storefront filter. |
| `mirrago_tryon` | Plugins | Shows the "Virtual Try-On" button. Requires the Mirrago plugin enabled on the store. |

Anything not on this list is a free-form tag: harmless, and it joins the product's text `search_key`.

**The colon rule.** `generateProductSearchKey` (`product/task/utils.ts:26`) filters out every tag containing `:` before building `search_key`. So `key:value` and `seller:*` tags are **deliberately excluded from text search** — they're facets, not keywords. Don't use a colon in a tag you want searchable, and don't try to make a facet searchable by also adding a colon-free duplicate unless the user asks.

**Consistency matters for facets.** `seller:` and `key:value` filters are built by scanning distinct tag values across products, so `seller:acme`, `seller:Acme` and `seller: acme` become three different sellers. Pick one spelling and reuse it for every product of that seller.

#### Setting tags at upload time

`tags` is accepted directly in the create-product body — `add-product.ts` spreads `...rest` into the new document, so whatever you pass is stored verbatim. No second call needed:

```json
{ "name": "...", "description": "", "continue_selling": true, "tags": ["seller:acme", "brand:nike"] }
```

`scripts/upload_direct_http.py` supports this two ways, and merges them (global first, then row, de-duplicated in order):

- `BLANXER_TAGS="seller:acme,brand:nike"` — applied to **every** product in the run.
- An optional `tags` column in the CSV — semicolon- or pipe-separated per row (commas are avoided so plain CSV stays safe): `coming_soon;color:red`.

Ask the user which tags they want before the run; don't invent them. If they name a behaviour ("mark these as coming soon", "these are all from Acme"), map it to the table above rather than inventing a new token.

#### Editing tags on existing products (one, some, or all)

**Preferred path: `POST /product/{store_id}/bulk_update` with `set.tags`.** It writes only the fields you name, so it cannot wipe `custom_fields` or `similar_products` the way the single-product route does, and it handles up to 500 products per call. `set.tags` **replaces** the array, so to add or remove a tag you still have to read the current tags first — but the write is one request, not N.

Use `scripts/manage_tags.py`, which does exactly that (read the current tags, compute the new set, write via `bulk_update` in chunks):

```bash
BLANXER_API_KEY=sk_… python3 scripts/manage_tags.py add "seller:acme"
BLANXER_API_KEY=sk_… python3 scripts/manage_tags.py add "coming_soon" --name-contains "diwali"
BLANXER_API_KEY=sk_… python3 scripts/manage_tags.py remove "coming_soon" --ids 66f…,66f…
BLANXER_API_KEY=sk_… python3 scripts/manage_tags.py set "brand:nike,main" --all
BLANXER_API_KEY=sk_… python3 scripts/manage_tags.py list
```

Modes: `add` (union, preserves existing), `remove` (subtract), `set` (replace the whole tag array — destructive, requires an explicit selector), `list` (dry inventory of which tag sits on which product). Selectors: `--all`, `--ids a,b,c`, `--name-contains <substr>`, `--has-tag <tag>`, `--channel <1|2|3>`. The script **dry-runs by default** and prints the per-product before → after diff; pass `--apply` to write. Always show the user the dry run first when the selector touches more than a handful of products.

**Why a script and not a one-liner:** the admin list `GET /product/{store_id}` does **not** return `tags` (see `product_list_fields` in `product.service.ts:16`) — it only gives you ids. Reading the current tag set therefore needs a per-product `GET /product/{store_id}/{product_id}`. The script does that read walk, then batches every change into `bulk_update` calls of 500.

**If you fall back to the single-product route** `POST /product/custom_fields/{store_id}/{product_id}`, remember it is a full replace: echo `custom_fields` and `similar_products` back or they're wiped. `bulk_update` has no such trap.

**Don't use the public list for this.** `GET /product/p/public/{store_id}` does return `tags`, but it's response-cached and filters out inactive and POS-channel (`channel: 3`) products — so it will silently miss most of a POS store's catalogue. Enumerate with the authed `GET /product/{store_id}`.

**Neither CSV bulk path handles tags.** `bulk_add` and `bulk_edit` both validate against a fixed column list (`bulk-product-add.ts`, `bulk-product-edit.ts`) that has no `tags` column, and rows missing any required column are dropped silently. Tags go through the create body, `bulk_update`, or the single-product `custom_fields` route.

### 0. Preflight — read the store plan (verified live 2026-07-20)

**Do this before Step 1** for any upload of >5 products.

```
GET https://api.blanxer.com/store/{store_id}
Authorization: Bearer <token>
+ CF browser headers (Origin/Referer/UA — this is a GET so it usually works without, but send them anyway to be safe)
```

**Verified response shape** (Example Store, 2026-07-20):

```jsonc
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "Example Store",
  "plan": "platinum",                     // ← top-level string, this is what to check
  "use_advanced_inventory": true,
  "customization": { "image_ratio": 2 },
  "setting": { ... },                     // payment secrets stripped for non-owners
  ...
}
```

**How to gate on it:**

- **`plan` is one of** `"pos"` / `"basic"` / `"premium"` / `"platinum"` / `"plus"` → paid plan. Skip the product-count check; `bulk_add` / SMS / Excel export all allowed.
- **`plan` is** `""` / `null` / `undefined` / missing → non-premium (free / lapsed / trial-without-plan). Also run `GET /product/pos/{store_id}` to count existing products. If `existing_count + planned_batch > 15`, **STOP and warn**: *"Store has no paid plan; capped at 15 products total. You have N; adding M would exceed the cap. Trim the batch or ask about upgrading."* Do not partial-upload — mid-batch failures leave orphan products with no batches.

For non-premium stores also disable any suggestions of `bulk_add`, SMS blasts, or Excel exports later in the flow — they'll all `not_allowed` regardless.

**Known store reference** (as of 2026-07-20): Example Store (`507f1f77bcf86cd799439011`) is on **platinum** — unlimited products, 2.75% Blanxer-Pay charge, 50 staff cap. Advanced inventory is ON. `image_ratio` is `2` (4:5 portrait). Skip this preflight for Example Store uploads unless the plan might have changed — but still worth a quick check if the batch is huge.

**⚠ Advanced-inventory detection — plan-first gate, then flags:**

```python
plan = (store.get("plan") or "").lower()
is_advanced_inventory = (
    plan == "platinum"
    and store.get("use_advanced_inventory") is True
    and bool(store.get("website_outlet"))
)
```

**The rule is the backend's: advanced = `use_advanced_inventory === true` AND `website_outlet` set** (every checkout, POS and stock path uses exactly this). Advanced inventory can be turned on for **Platinum and POS** plans (`canUsePos`); a store with the flag but no `website_outlet` is half-migrated: treat it as non-advanced. The plan check in the snippet above is a safety net for data drift on other plans, not the rule.

**⚠ Never auto-run `POST /inventory/enable`.** Platinum or POS plan, NOT bodyless (outlet fields), and **one-way**: it seeds `OPENING_BALANCE` batches from current quantities and sets `website_outlet`. Two BETA stores are blocked. From 2026-10-18 it can be retried after a failure, reuses a store's single existing outlet (POS-signup stores), counts stock already in batches only once, and sets every total from the batches. If the user asks for it, hand them the payload and confirm the outlet fields; never fire it as a side-effect of an upload.

**Branch on the two flows:**

| Mode | Product-create body | Stock adjustment | Stock read |
|---|---|---|---|
| **Advanced** (`use_advanced_inventory` + `website_outlet`) | `quantity` forced to 0; must call `POST /inventory/stock-in` per outlet after | `write-off` / `transfer-stock` / `stock-in` on the batch ledger. Editing quantity via product-edit is **ignored**. | `/inventory/list`, `/inventory/summary`, `/inventory/batch` |
| **Non-advanced** (flag off, or no `website_outlet`) | `quantity` and each `variants[].quantity` in body **is** the stock — no follow-up call | `POST /product/variant_inventory/{store_id}/{product_id}` with the full payload + `expected_quantity` (moves by the difference on the new backend; sets the value on the old one). Owner/manager. | `GET /product/pos/{store_id}` or `GET /product/{store_id}/{product_id}`. **`/inventory/*` endpoints return empty** because there's no `Batch` collection populated. |

Full endpoint reference for both paths lives in `references/api.md` under "Advanced-inventory detection" and "Non-advanced path".

**Python snippet for the plan check:**

```python
import json, urllib.request
req = urllib.request.Request(
    f"https://api.blanxer.com/store/{store_id}",
    headers={"Authorization": f"Bearer {token}",
             "User-Agent": UA, "Origin": "https://app.blanxer.com", "Referer": "https://app.blanxer.com/"})
store = json.loads(urllib.request.urlopen(req).read())
plan = store.get("plan") or ""
is_premium = plan in {"pos", "basic", "premium", "platinum", "plus"}
```

**Do not surface** staff-user limits or payment service-charge tier differences during an upload — they're irrelevant to the product flow. Only mention them if the user asks about plans, staff, or payment charges specifically. Reference table (for on-demand answers):

| Plan | Max staff users | Blanxer-Pay charge |
|---|---|---|
| Basic | 5 | 3.9% |
| Premium | 20 | 3.0% |
| Platinum | 50 | **2.75%** (lowest) |
| POS / Business Plus | unlimited | POS 3.9%, Plus 3.0% |
| (No plan) | can't invite | n/a |

(Own-gateway transactions = 0% regardless of plan.)

### Cost price: product vs batch (read before any stock-in or cost change)

On advanced-inventory stores there are **two costs**, and they are not linked:

- **Product Cost Price** (`cost_per_item` on the product / variant): the cost **suggested for new stock**. Set it at create time to the bill's cost rate — the upload scripts do (`cost_per_item = cost rate`).
- **Batch cost** (`cost_price` on each stock batch, set once at stock-in): what those units really cost. **Every profit figure uses the batch cost** (copied onto each sale), never the product's Cost Price.

Rules for every stock-in (upload, `/inventory/stock-in`, `/inventory/bulk-stock-in`):

1. The cost is the **purchase cost per unit** from the bill. Never 0, never the selling price. When the user gives no cost, ask Blanxer for the suggestion: `POST /inventory/item-costs` `{store_id, items:[{product_id, variant_id?}]}` → `suggested_cost` (the last correct batch cost, else the product's Cost Price, else `null` → **ask the user**).
2. Before posting, `POST /inventory/stock-in-check` with `accept_kinds: ["equals_price"]`. Any warning (`above_price`, `equals_price`, `cost_jump`, `cost_drop`) → show it and get the user's OK first. The upload scripts stop on cost 0 / ≥97% of the selling price unless `BLANXER_CONFIRM_COSTS=1` (`CONFIRM_COSTS = true` in `upload_loop.js`).

**Changing a product's Cost Price does NOT fix past profit.** If the user says the cost was wrong, correct the **batches**:

- One batch: `POST /inventory/batch-cost/preview` `{store_id, batch_id, new_cost}` → show what changes (sales restated, profit change, supplier note) → `POST /inventory/batch-cost/correct` with `reason` and a `client_request_id`.
- Several batches of one item: `POST /inventory/batch-cost/preview-many` / `correct-many` `{store_id, batch_ids, new_cost, reason, supplier_adjust, client_request_id (8–75 chars)}`.
- Ask whether supplier balances should follow (`supplier_adjust`); default **no**.
- Owner / manager only. The correction restates every past sale from the batch on its own date; analytics catch up within minutes; re-download reports.

**Store-wide audit — "profit looks wrong", "margin is 0% / negative", "cost = selling price":** run `scripts/fix_batch_costs.py` (dry run first, always):

```bash
BLANXER_API_KEY=sk_… python3 scripts/fix_batch_costs.py --preview --out batch-costs.csv   # dry run: CSV + totals, nothing changes
BLANXER_API_KEY=sk_… python3 scripts/fix_batch_costs.py --apply                          # after the user approves the CSV
```

It flags batches at cost 0 (any date) or at the selling price (−3% / +5%, received before 21 Sep 2026, when the dashboard pre-filled the selling price as cost). It also flags costs more than 5% above the price as typos. The new cost comes from the product's Cost Price when it is above 0 and below the price. Otherwise it comes from the newest correctly costed batch of the same item. Otherwise the user must enter it. Typos are never auto-fixed. The CSV lists every flagged batch with its source and the "user must enter" rows. Hand those to the user, then correct them one by one with the endpoints above. The same rules run server-side as `scripts/fix-prefilled-batch-costs.ts` in the backend, for Blanxer staff with database access.

### Post-upload adjustments

When the source (notebook, count) says an already-uploaded product's quantity should change, DON'T re-create the product. Adjust the batch ledger instead.

**Bundles keep no stock of their own** (a product with `bundle.items`, incl. a bundle offer's product). What a bundle can sell is the fewest full sets its items make; every read gives that number (product page `bundle.sets`, lists, `GET /product/{store}/{id}`, the website stock check). Never stock in, write off or count-correct a bundle: change its items' stock. Blanxer refuses a stock-in on a bundle ("is a bundle: it has no stock of its own", backend from 2026-11-04). A price, name, short description or photo changed on a bundle offer's product becomes the offer's too.

**Every stock move takes a `client_request_id`** (stock-in, bulk stock-in, write-off, transfer-stock, adjust-batch; backend from 2026-10-18). Make one per intended move and **reuse it when you retry after a timeout**: the backend applies it once and answers the retry from the first one. A new move gets a new id. (The older backend ignores the field, so a retry there doubles the stock: check `/inventory/list` before retrying.) Quantities are whole numbers.

- **Decrease** (e.g. notebook says "-1"): fetch `batch_id` via `GET /inventory/batch/{store_id}?product={id}&outlet={outlet_id}&hasStock=true`, then `POST /inventory/write-off` with `subtype: "COUNT_CORRECTION"` and `{batch_id, quantity: n}`.
- **Increase — a miscount on a batch you already have:** `POST /inventory/adjust-batch` with `{store_id, outlet_id, batch_id, quantity, subtype: "COUNT_CORRECTION"}` (or `"SYSTEM_FIX"`). This raises **that** batch's on-hand in place, so a correction no longer spawns a phantom batch at a possibly-wrong cost. This is the right call for "the shelf has 3 more than the system says".
- **Increase — genuinely new stock arriving:** `POST /inventory/stock-in`, which creates a new batch (correct: new delivery, its own cost price and dates).
- **Fix a batch's dates or bin** (typo'd expiry, missing mfg date): `POST /inventory/update-batch` with `{store_id, outlet_id, batch_id, mfg_date?, expiry_date?, bin_location?}`. `null` clears a field, omitted leaves it. It deliberately **cannot** change quantity or `batch_code` — quantity stays on stock-in/write-off/adjust so the ledger can't diverge, and `batch_code` keeps matching the supplier's paperwork. Writes no ledger row. Worth doing: `expiry_date` drives the expired / expiring-soon cards, the expiring filter, the export, **and sell order**.
- **Move between outlets**: `POST /inventory/transfer-stock` with `{target_outlet, batches:[{batch_id, quantity}]}`, or `items:[{product, variant_id?, quantity}]` to let the server pick the batches (both outlets must be this store's). Note it **copies** `bin_location` and the dates onto the destination batch, so fixing them at the source afterwards does not update the copy.
  - **Read `pending` in the answer.** On a store with transfer approval on, `pending: true` means the units have **not arrived**: the receiving outlet must accept them first. Say "sent, waiting for the outlet to accept", never "transferred".
  - Waiting transfers: `GET /inventory/transfers/{store_id}?direction=incoming|outgoing|all&status=PENDING`. Then `POST /inventory/transfers/{store_id}/{id}/accept`, `/decline` (needs a `reason`; can decline only some `items`) or `/cancel` (by the sender). Accept only when the user says the goods are there.
- **Verify**: `GET /inventory/list/{store_id}?outlet={outlet_id}&product_id={id}` — check `current_stock`. For the full picture on one product (stock by outlet, in/out flow, sales at true batch cost, batch age and expiry, cost by supplier, recent movements) use `GET /inventory/product/{store_id}/{product_id}?days=90`.

**Sell order is FEFO, not FIFO.** `handle-inventory-reduction.ts` sorts candidate batches by `expiry_date` first and `created_at` only as the tie-break, so the batch that expires soonest is consumed first; batches with no expiry date sort after those, oldest first (which degrades to plain FIFO when nothing has an expiry). This means a wrong `expiry_date` doesn't just skew a dashboard card — it changes which stock gets sold. (Some older comments in the repo still say FIFO; the allocation code is the one that counts.)

Full endpoint bodies, subtypes (`DAMAGED|EXPIRED|LOST|THEFT|COUNT_CORRECTION|PURCHASE_RETURN|SYSTEM_FIX`), and the "adjust to target quantity" recipe are in `references/api.md` under "Inventory adjustment".

### 5. Verify after upload

When the loop reports done, navigate the tab back to `https://app.blanxer.com/dashboard/products`, take a screenshot, and spot-check the top 3 rows against the CSV (name, selling price, inventory count). Report total uploaded, total failed, and any errors. If any item failed, list its index, name, and error so the user can retry just those.

Then reconcile against the source if possible: total quantity, total cost amount, etc. — handwritten bills usually have a stated grand total at the bottom that should match.

### 6. Generate + download the barcode PDF (automatic)

**Do this without being asked** — the user needs to physically stick labels on the goods, so the PDF is the whole point of the upload. Fire it as soon as step 5 reconciles cleanly.

1. Collect the `product_id`s from the upload loop (they're already in your log/`progress.jsonl`).
2. Fetch authoritative on-hand stock via `GET /inventory/list/{store_id}?outlet={outlet_id}&per_page=100` — this catches any post-upload write-offs (e.g. "-1 pc less" notebook corrections) so the label count matches physical inventory.
3. Build `quantities = {product_id: current_stock, ...}`. For **variant products, key by `variant._id`** instead of `product._id` — mixing will drop labels.
4. `POST /order/print_request/{store_id}` with `{"orders": [pids], "print_for": 2}` → grab `id` from response (this is `print_id`).
5. `GET /product/generate_barcode_quantity/{store_id}/{print_id}?token=<JWT>&quantities=<url-encoded-JSON>&show_name=true&show_store=false&show_price=true&show_barcode=true` → save response bytes to a `.pdf` file. **`show_store=false` is a sticky the user preference** — product name goes on top, not the store name (which is redundant on Example Store labels).
6. **Copy the PDF into the source folder** (e.g. next to the input CSV / into `<DDMMM Entry>/barcodes.pdf`) so the user finds it without hunting.

**⚠ Cloudflare on BOTH calls:** send the browser headers (`User-Agent`, `Origin`, `Referer`) on the print-request POST **and** on the PDF GET. The GET returns `403` without them even though the JWT is in the query string. Confirmed 2026-07-20.

**⚠ Sticky label preference for the user's stores** — `show_name=true` + `show_store=false`. Product name at the top; store name suppressed (redundant on his labels). Both `upload_direct_http.py` and `reprint_barcodes.py` already default to this — don't undo it unless the user explicitly asks for the store name back. Other useful flags to pair: `show_price=true`, `show_barcode=true`, `show_variant=true` (for variant products), `show_crossed_price=true` (if you want the compare-at-price crossed out), `use_alt_barcode=true` (variant-level barcode instead of parent).

**⚠ No print-preview endpoint exists.** Blanxer has no "render this print request as HTML/JSON so I can inspect the layout before printing" route. The generated PDF **is** the preview — save it, open it locally, verify the layout, then physically print. If the layout is wrong, re-issue with different flags (a print request is single-shot but cheap to recreate). Two adjacent read endpoints that sound like previews but aren't:
- `GET /order/print_request/{store_id}/{print_id}` — returns the order/product IDs the print request was created for, NOT a layout preview.
- The `POST /order/print_request/…` response body includes `{success, id}` — no layout data.

**⚠ The `orders` field is a misnomer** — it takes product IDs, not order IDs. `print_for: 2` = barcodes; `1` = shipping labels.

**Skip this step only if the user explicitly says "no labels needed"** — otherwise assume they want the PDF and produce it. Full endpoint reference, all label-style query flags (`show_variant`, `mrp_label`, `jewelry_tag`, etc.), and the simpler `generate_barcode` (no-quantities) variant are in `references/api.md` under "Barcode PDF generation".

### Reprinting barcodes on demand (no fresh upload needed)

When the user asks to print labels for **existing** products ("reprint labels for the 12/7 batch", "give me 3 spare tags for row 22"), don't re-upload — use the same print-request flow with the products' existing IDs. Use `scripts/reprint_barcodes.py`:

```
BLANXER_API_KEY=sk_...  BLANXER_PRODUCT_IDS=6a00...79,6a00...80  \
  python3 ~/.claude/skills/blanxer-skill/scripts/reprint_barcodes.py
```

Or search by name substring via `BLANXER_PRODUCT_QUERY="12/7"`, or pass explicit per-product counts via `BLANXER_QUANTITIES='{"6a00...79":3}'` for the by-quantity mode. Default = simple mode (one label per live stock unit).

Print requests are one-shot but **fully independent of the upload session** — nothing about the sk_ key or session state ties them together. Product barcode values are persistent (set once at create time), so a reprint months later produces the same scannable codes. Two modes:

- **Simple** (`GET /product/generate_barcode/{store_id}/{print_id}`) — one label per live stock unit; default choice when the user just says "reprint labels".
- **By-quantity** (`GET /product/generate_barcode_quantity/...`) — caller picks exact copies; use when they want a specific count irrespective of stock ("3 spare tags").

Both need CF browser headers on POST + GET. Full recipe (product-ID discovery via `/product/pos/{store_id}` or `/product/{store_id}/{product_id}`, mode selection, variant keying) in `references/api.md` under "Reprinting barcodes on demand".

## Auditing and repairing broken product images

Use when the user says product photos are missing / broken / "check the images online", or after a CDN change. Verified 2026-11-25.

**What happened to the CDN (2026-11):** `cdn2.blanxer.com` is a CNAME to a CloudFront distribution that no longer resolves (no A record, also from public DNS such as `dns.google`). Every `image_urls` entry, logo, favicon and hero image still on `cdn2` is broken on the storefront. New uploads (`POST /product/{store}/file`, `POST /file`) now return `https://d1ini6dz8s87i5.cloudfront.net/...`, which works, but **the old `cdn2` keys answer 403 on the new host**, so swapping the host in old URLs does not fix them. The files are gone from what the CDN serves. `https://cdn-cf.blanxer.com/...` (R2: BlanxerAI images, `ai-images/` and `ai-library/`) is unaffected. Check this again before relying on it; infra may restore the old files.

**Recipe:**

1. `GET /product/pos/{store_id}` → ids; `GET /product/{store_id}/{id}` for each (full `image_urls`, `image_alts`, `bundle`, `long_description`).
2. Fetch every URL with the browser headers. Count 2xx as live. Retry DNS errors 3 times before calling a URL dead (resolvers flap). Report per product: live / dead / none.
3. Decide per product:
   - Some live → keep only the live URLs, in their order.
   - None live, **bundle** (`bundle.items` set) → make a set photo from its items' live photos (free composite below), or `POST /promotion/{store}/bundle-image` (BlanxerAI, **charged to the store's AI allowance**: ask first).
   - None live, plain product → look for the same product's photo elsewhere in the store (a duplicate or older listing), else ask the user for photos. Don't invent product photos.
   - No photos at all on a POS-only (`channel: 3`) product → leave it.
4. Write back with handler #1 (`POST /product/general/...`), resending every field (see the warning there). Test on one product, read it back (photos changed, `long_description` and name unchanged), then do the rest.
5. Fetch every URL again and confirm all are 2xx. Then grep the storefront HTML (`curl -sL https://<domain> -A "Mozilla/5.0"`) for leftover `cdn2.blanxer.com` links: logo, favicon and hero images live in store customization, not on products. Tell the user those need re-uploading in Store Settings / Appearance. The API key flow doesn't cover them here.

**Free bundle photo from the items' own photos.** Works when the item photos are clean white-background studio shots (BlanxerAI `product_studio` photos are). Match the store's other photos: same canvas (`image_ratio` 2 → 1024×1280 for photos made at that size; check what the others actually are) and a similar fill (about 90% of the width for a set). Lay items side by side without overlap: multiply-blending on white keeps their soft shadows, and overlapping white packaging would show through. Use only the items in `bundle.items`; a promo gift named in the description (e.g. "free oil") is not part of the bundle.

```python
from PIL import Image, ImageChops, ImageOps
def cut(path, thr=242):                       # crop to the non-white product
    im = Image.open(path).convert("RGB")
    m = ImageOps.invert(im.convert("L")).point(lambda p: 255 if p > 255 - thr else 0)
    return im.crop(m.getbbox())
def set_photo(items, out, W=1024, H=1280, side=50, top=150, bottom=1160, gap=40):
    """items: [(photo_path, relative_height)], e.g. 500 ml bottle 1000, 500 ml jar 600, 50 ml oil 780."""
    parts = [(c := cut(p)).resize((int(c.width * h / c.height), h), Image.LANCZOS) for p, h in items]
    total = sum(c.width for c in parts) + gap * (len(parts) - 1)
    s = min((W - 2 * side) / total, (bottom - top) / max(c.height for c in parts))
    parts = [c.resize((round(c.width * s), round(c.height * s)), Image.LANCZOS) for c in parts]
    gap = round(gap * s); x = (W - sum(c.width for c in parts) - gap * (len(parts) - 1)) // 2
    canvas = Image.new("RGB", (W, H), "white")
    for c in parts:                               # bottoms aligned on one baseline
        layer = Image.new("RGB", (W, H), "white"); layer.paste(c, (x, bottom - c.height))
        canvas = ImageChops.multiply(canvas, layer); x += c.width + gap
    canvas.save(out, "JPEG", quality=93)
```

Look at the result next to the store's other photos before uploading. Upload it with `POST /product/{store}/file` and set it with handler #1.

**Not usable for this:** `POST /ai/{store}/library/upload` (base64 → R2) answered 400 "Could not read that image" for valid JPEG/WebP on prod (2026-11-25).

## Offers and discount codes

Blanxer's **Offers** replace coupons: automatic discounts, discount codes, buy more save more (tiers), buy X get Y, bundles, free gifts and free delivery, on the website, manual orders and POS. **The server prices everything; never compute a discount yourself.** Full routes and bodies: `references/api.md` → "Offers".

1. **Use the Blanxer MCP if it is connected.** `blanxer_how_to { operation }` (`create_discount_code`, `create_automatic_offer`, `buy_more_save_more`, `buy_x_get_y`, `free_gift`, `bundle_offer`, `offer_performance`) gives the exact call, and `blanxer_create_offer` / `blanxer_update_offer` / `blanxer_set_offer_status` / `blanxer_quote_cart` / `blanxer_get_offer_performance` do the work. They check ids first and merge partial edits. The direct API below is the fallback and the reference.
2. **Every store has Offers** (since 2026-10-20). There is nothing to install or switch on, and a store without an `offers` entry in `store.plugins` has them too. Old coupons move over by themselves with the same codes and counts.
3. **Create** with `POST /promotion/{store_id}` (owner/manager). Show the user the offer in plain words first (what the customer gets, products, dates, limits, where it works) and create it after their yes. **Update replaces the whole offer, and a field you leave out goes back to its default**: read it (`GET /promotion/{store_id}/{id}`), change the field, send **everything** back, including the newer fields (`tiers.levels[].gifts`, `bxgy.levels`, `bundle.images`, `bundle.separate`, and all of `display`). Dropping one silently removes that gift, step or picture from a live offer. Pause / resume / archive with `POST /promotion/{store_id}/{id}/status`.
4. **Orders with a code** (manual or POS): quote first with `POST /promotion/{store_id}/quote` (`channel: 'manual' | 'pos'`, the lines, `code`, `place`, the customer's phone). Tell the user the total and which offers apply, then create the order with the same lines plus `code` (and `removed_offers` / `gift_choices` if the user chose). A code the server refuses creates nothing; report its message.
5. **Never add gift lines.** Quote lines with `added_by` (gifts, free buy-X-get-Y items) are added by the server on every order. Sending them as products charges them as extra items.
6. **Stock is unchanged by offers, in both inventory modes.** Gifts and free units are real order lines at 100% off: the server holds and reduces them exactly like paid units (simple stores: the product `quantity`; advanced stores: the selling outlet's batches, FEFO, batch cost into cost of goods). A gift that is out of stock is left off; it never fails the order. Don't adjust stock for gifts by hand.
7. Staff discounts still work: `discount` on admin create and POS applies **after** the offers.
8. **Newer options:** a tier can give free gifts, with or without a discount (`tiers.levels[].gifts`, "buy 3, get a cap"); buy X get Y can have steps (`bxgy.levels`, "buy 2 get 1, buy 5 get 3"); a bundle can carry its own pictures; and `display` sets how the offer looks on the website (`headline`, `card_text`, `cart_text`, `top_bar_text`, `look`, `cover_image`).
9. **"Put these products on sale from Friday to Sunday" is usually a campaign, not an offer.** See the next section for which to pick.

**Coupons** (`/coupon/{store_id}`) are the old system. Blanxer copies each one into Offers, so its codes work, but make new codes with `POST /promotion`: it has every kind and rule. Only if `GET /public/promotions/{store_id}` answers `enabled: false` (Blanxer has offers off on its servers) are codes coupons again.

## Offer campaigns and flash sales (plugin)

The **Offer Campaigns** plugin (`offer_campaigns`) schedules a sale: at the start time it **rewrites the real prices** of the chosen products, and at the end time it puts the old prices back. A **flash sale** is a campaign with a countdown, units held during checkout and a limit per order. Routes and bodies: `references/api.md` → "Offer campaigns".

**Campaign or offer?**

| The user wants | Use |
|---|---|
| A sale price shown on products, everywhere, between two times ("20% off all shoes this weekend") | Campaign |
| A flash sale with a countdown and "sold so far" | Campaign with `flash_sale` |
| A code, buy X get Y, tiers, a gift, a bundle, free delivery, or a rule about the cart | Offer (section above) |

1. **Use the Blanxer MCP if it is connected:** `blanxer_how_to { operation: "offer_campaign" }` or `"flash_sale"`, then `blanxer_create_offer_campaign` (it previews first), `blanxer_list_offer_campaigns`, `blanxer_get_offer_campaign`, `blanxer_set_offer_campaign_status`, `blanxer_switch_offer_campaigns`.
2. **The plugin has to be on** (`store.plugins` → `offer_campaigns`). It is free and has no settings. If it is off, switch it on yourself as part of the same request: `POST /store/{store_id}/update_plugin { "name": "offer_campaigns", "details": {} }` (owner / manager). Say in the preview that you will, so one yes covers both. First look at `GET /offer-campaign/{store_id}`: scheduled campaigns start running again once it is on, so name them. Send this only when it is missing. Switching off is `delete_plugin { "name": "offer_campaigns" }`, never while a campaign is active: its sale prices would stay.
3. **Always preview, then show the user, then create.** `POST /offer-campaign/preview/{store_id}` returns how many items change, a sample of old and new prices, and what is skipped and why. Tell the user the products, the new prices, and the start and end **in Nepal time**, and create after their yes. **A campaign can't be edited afterwards**: cancel it before it starts, or end it, and make a new one.
4. **Times are ISO with a zone.** Send Nepal time as `2026-12-26T10:00:00+05:45`. A time without a zone is read in the server's zone, not Nepal's.
5. **Things to warn about:**
   - `fixed_price` sets every chosen item to that price, so it **raises** anything cheaper. Check the sample.
   - Items already in another running campaign, items with no price, and items whose price wouldn't change are skipped.
   - Prices are rounded to whole rupees.
   - Codes and offers still apply on top of the campaign price, unless the offer has `skip_on_sale`.
   - If someone edits a price during the campaign, that new price is kept when it ends.
6. **Status:** `scheduled` → `active` → `completed`, or `cancelled`. Start and end happen by themselves within about a minute. Start now with `/apply`, end now with `/revert` (prices go back at once), cancel a scheduled one with `/cancel`. A running campaign can't be deleted: end it first. Starting, ending and deleting change live prices or records, so ask first.
7. **How is the flash sale going?** `GET /offer-campaign/live/{store_id}/{campaign_id}` → units sold, orders, units in checkout now, what is left, and when it sold out.

## Bank & cash accounts (plugin)

Since backend PR #360 (2026-11-01) keeping bank / wallet / cash balances in Blanxer is the **`money_accounts` plugin** ("Bank & cash accounts"). Most stores don't have it.

1. **Check it first:** `store.plugins` has `money_accounts` (the MCP's `blanxer_get_store_context` → `money_accounts.installed`).
2. **Not installed: never ask which account money went into or came from.** Record payments, refunds, expenses and stock-in payments without an account (refunds: an open drawer, store credit or "outside"; stock-in "paid now" as `payment_method: CASH`). The money waits in Finance → Reconcile, as any payment with no account always did.
3. **Installed:** ask which account, never guess (as before).
4. **Installing is the owner's action in the dashboard** (Plugins → Bank & cash accounts). Don't install it through the API on your own. What it does: every connected payment channel (eSewa, Khalti and other online gateways, BlanxerPay, the Fonepay QR at the counter per merchant) gets its own account, already linked; accounts can be renamed later and keep their statements. Endpoints in `references/api.md` under "Bank & cash accounts plugin".
5. **Receive a customer's payment** (`POST /pos-finance/customer-entry/{store_id}/{customer_id}`, `type: PAYMENT`): `shift_id` / `bank_account` are optional. With neither, the customer's orders are paid and the money waits in Reconcile.
6. **Connecting the counter Fonepay** needs no account: with the plugin on, Blanxer links one itself.

## Pooled stock (selling online from several outlets)

From the multi-outlet release (live). Opt-in per store, and most stores never have it. Endpoints, bodies and errors: `references/api.md` → "Pooled stock".

1. **Check first:** `GET /store/{store_id}/checkout/fulfilment` → `fulfilment.online_stock === 'pooled'` (the MCP's `blanxer_get_store_context` → `online_fulfilment.pooled`). **Not pooled = everything works exactly as before:** skip this section, and don't send its new fields.
2. **Who turns it on:** Blanxer support allows it (super admin `pooled_allowed`; Platinum + advanced inventory, 2+ pool outlets that can ship), then the owner switches it on and picks the pool outlets, routing and display in the dashboard. Don't change `online_stock`, `pool_outlets`, routing or `website_display` through the API without the owner's explicit yes.
3. **Stock:** the website sells the pool: each pool outlet's stock minus its `online_buffer` (units kept for walk-ins), added up. Stock-in, write-off, transfer and count corrections stay per outlet, with the same calls.
4. **Manual orders:** get the staff plan first (`POST /order/{store_id}/checkout-plan`), tell the user the parcels (which outlet sends what), the delivery and the total, then create with `checkout_plan_id`. **Never work out a pooled store's delivery from the delivery matrix**: each outlet can have its own rates. A 409 `CHECKOUT_PLAN_STALE` carries a fresh `plan`: show it and resend with its `plan_id` only after the user's yes. `outlet` forces one outlet.
5. **A split checkout is several normal orders** (`orders[]`, linked by `checkout_group`). Each is packed, booked, returned and refunded on its own. To cancel, **ask "only this parcel or every parcel?"** and send `group_scope` accordingly; the default cancels one.
6. **`HELD_IN_CHECKOUTS` now fires at any pool outlet** (a counter sale, write-off, transfer or stock edit there can take units a website shopper is paying for). The lines say `pooled: true` with the pool's `in_stock` / `held` and the outlet's `outlet_stock`. Report it and resend with `confirm: ['HELD_IN_CHECKOUTS']` only on the user's yes.
7. **Delivery charge per outlet** (`mode` store / store_plus / own / free): read with `GET …/outlet/{outlet_id}/delivery-charge`, show the user the change, then `PUT`. Copying one outlet's rates to others answers 409 `REPLACE_OUTLET_RATES` when it would overwrite an outlet's own changes: ask first. COD per place stays store-wide.
8. **Between locations is a record, not a ledger.** `FulfilmentEntry` rows exist only on pooled stores, written when an order's goods leave an outlet other than where its money was received (website / COD = online; a pickup paid at another outlet = that outlet), reversed on cancel / return / refund with goods, moved on Fulfil from. **There is no settled status and no settle action**, and nothing is posted to the books: never "settle" it or record a payment between outlets on your own. Read it with `GET /omni-analytics/between-locations/{store_id}`; export with `POST /reports/{store_id}` type `between_locations`. "Shipped for online" per outlet works on any advanced store.
9. **Movement label:** a SALE movement with `subtype: 'ONLINE_FULFILLED'` is an online order whose stock this outlet sent ("Online order (fulfilled here)"). It is not a counter sale.
10. **Outlet limit:** creating an outlet past the store's limit (`OUTLET_LIMIT`, default 3, set by Blanxer super admin) is refused; existing outlets keep working. Tell the user to ask Blanxer support; there is no other way around it.

## Money, returns and other daily work

The Blanxer MCP has a tool for each of these and is the safer way (it previews, and a repeat is not booked twice). Bodies for the direct API: `references/api.md` → "Daily work routes".

| The user says | MCP tool | Direct API |
|---|---|---|
| "NCM paid me for these orders" | `blanxer_get_cod_report`, `blanxer_record_cod_settlement` | `/pos-finance/cod/...` |
| "I paid the supplier 20,000" | `blanxer_record_supplier_entry` | `/pos-finance/supplier-entry/...` |
| "Move 50,000 from eSewa to the bank" | `blanxer_transfer_between_accounts` | `/pos-finance/bank-transfer/...` |
| "The customer returned it / wants another size" (online order) | `blanxer_return_online_order` | `/order/.../return-preview`, then `/return` |
| "The returned one is broken" | `blanxer_mark_return_damaged` | `/order/.../return-damaged` |
| "Cancel the pickup", "ask NCM to send it back" | `blanxer_courier_request` | `/order/.../dash/cancel`, `/ncm/return`, ... |
| "Who are my members, add 100 points" | `blanxer_list_loyalty_members`, `blanxer_adjust_loyalty_points` | `/membership/...` |
| "Add a size chart to these kurtas" | `blanxer_save_size_guide` | `/size-guide/...` |
| "What are people waiting for?" | `blanxer_get_restock_demand` | `/stock-alert/demand/...` |
| "Profit by branch", "sales by product" | `blanxer_get_business_report`, `blanxer_get_sales_breakdown` | `/reports/preview/...`, `/omni-analytics/overview/...` |

Rules for all money routes:

1. **Show it, get a yes, then send it once.** Who, how much, which account, which date.
2. **Ask which account.** Never pick one because it is the only one that looks right.
3. **Send a `client_request_id` where the route takes one** (one new id per action) and use the same id if you have to try again. The server then books it once.
4. **After a timeout, read before you repeat.** Look at the ledger or the order first.
5. Courier requests reach the real courier at once and can cost money.

## Failure modes to watch for

- **Bearer token expired (401)**: Tell the user to reload the Blanxer tab (it'll refresh the token), then retry the loop from where it stopped. Don't silently re-run successful items.
- **Duplicate name**: Blanxer permits duplicates by default but it's confusing for the user. If the CSV has duplicate product names, surface that in step 3 and ask whether to suffix them.
- **Non-numeric qty/price**: Skip those rows in step 1 with a count, surfaced in the dry-run summary.
- **Photos broken on the storefront / image URL won't resolve**: probably the 2026-11 CDN move, not your upload. See "Auditing and repairing broken product images".
- **Missing outlet match**: Don't pick an outlet on the user's behalf if the name is ambiguous. Show all options.
- **Network reader being flooded**: When debugging, the tab makes background polling GETs to `/store/{id}` that drown out the interesting POSTs. Use a fetch interceptor (`window.fetch = ...`) to filter to non-GET methods if you need to look at request bodies live.

## Direct-HTTP path (API key — the only supported path)

Use `scripts/upload_direct_http.py`. It handles the `sk_` → Bearer JWT exchange (`POST /api-key/check`), sets the Cloudflare-safe browser headers, and runs create + stock-in per row.

```
BLANXER_API_KEY=sk_...  BLANXER_OUTLET_ID=<outlet_id>  BLANXER_CSV=<csv_path>  \
  python3 ~/.claude/skills/blanxer-skill/scripts/upload_direct_http.py
```

Optional env vars: `BLANXER_CHANNEL` (default 3=POS), `BLANXER_DELAY_S` (default 3s), `BLANXER_BARCODE_PDF` (default `<CSV dir>/barcodes.pdf`, `""` to skip). The script derives `store_id` from the key (chars 3..27) and prints the resolved store name before running. Confirm it before letting it loose on production data.

**If the user doesn't have a key**, direct them to their Blanxer dashboard: **Store Setting → API Key** to generate one. No fallback path — session tokens and Chrome-tab injection are not supported.

## Reference

- `scripts/upload_direct_http.py` — turnkey direct-HTTP uploader (sk_ key → exchange → CF headers → create + stock-in loop). Use this for API-key uploads.
- `scripts/manage_tags.py` — add / remove / replace product tags in bulk. Reads current tags per product, then writes through `bulk_update` in chunks of 500. Dry-runs by default.
- `scripts/upload_loop.js` — parameterized loop you paste into the tab (browser path).
- `references/api.md` — captured request/response examples + full endpoint reference table.

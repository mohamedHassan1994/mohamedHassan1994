# Producer images for resellers (CEC-I1976)

Research report for the card "Research: producer assortment images (category, boxes, options) for resellers". It covers how pictures travel today from a producer to a reseller, where that breaks, what each supplier API offers, the possible directions with effort, and one recommendation.

Code read on 2026-12-20: cec `dev` 69d8aa8bc, with categories f9bcee3, options e75f867, boxes 6d1c0de and portal f9c9b86e6 as pinned there, and plugins `dev` 60243b6. Line numbers refer to those commits. The reproduction steps were checked against the code, but they still need one run on staging. They can't be run locally, because the local environment writes to the production bucket.

## Summary

Three things changed on dev after the card was written on 9 Nov:

- **Probo pictures and reseller copies (27 Nov, cec 08371bd49 and plugins 8dd15b5).** The Probo plugin now stores product and option pictures. After every plugin sync, for every supplier, the gateway copies the picture files to the resellers' copies.
- **Shop tiles (19 Nov, portal fbc4b8dae).** The shop option tiles now read from the right disk.
- **Old link path removed (26 Nov, 746a1b12e).** The assortments service is gone, and the old link path went with it.

What still breaks:

1. **A local producer's change never reaches the reseller.** No file is copied when a producer changes a category, box or option picture. A changed option picture even replaces the reseller's working picture with a path whose file isn't in the reseller's folder.
2. **A reseller copy with a picture never gets a newer one.** If the copy already has a picture, a newer one doesn't arrive through a sync or through an edit.
3. **A file replaced under the same name is never copied again.**
4. **Only Probo stores supplier pictures.** DWD, Flyeralarm and De Groot offer pictures that we ignore. Print.com, Saxoprint and Cartim offer none.

Also found:

- The cross-tenant file read (`tfi`) has no access check at all.
- Two of the three suspected bugs are real.
- Probo's option pictures are SVG, and the thumbnail route can't read SVG.

**Recommendation: direction C.** Keep the copy model Reymon built, and move the storing of supplier pictures into the gateway, so there's one implementation and the storage keys stay in the gateway. Then close the edit and refresh gaps. That's about 9–10 working days, spread over the follow-up cards in section 5.

## 1. Current flow for a local producer

1. **Storage.** A category, box or option keeps its pictures in `media` as paths relative to the owner's folder, for example `folder/file.png` (`microservices/categories/.../MediaUsageController.js:7-14`).
   - The files sit on the `assets` disk under `assets/<owner uuid>/<path>`.
   - An upload is accepted only if the file exists in the tenant's folder and can be read as an image (`gateway/app/Http/Requests/MediaImageValidatorTrait.php:15-38`).
   - The disk is `'visibility' => 'public'` (`gateway/config/filesystems.php:125`), so every stored picture is public.
2. **Adoption is a clone.** The portal calls `POST categories/{id}/clone` (`PrintProductProducerCategory.vue:236`, `useCategoryCreation.js:136`).
   - The gateway forwards the call (`CategoryController.php:461-487`).
   - The categories service copies `media` into both `media` and `ref_media` on the category, the boxes and the options (`CategoryController.js:1824-1827`, `:1844-1845`, `:1854-1855`).
3. **File copy, once.** The gateway copies every path the copy points to, from the producer's folder to the reseller's, unless the file is already there (`CategoryController.php:523-527` → `Services/Tenant/Categories/ClonedMedia.php:59`).
4. **Rendering.** The manager and shop components ask `GET /media-manager/file-manager/thumbnails?disk=assets&path=<media[0]>` (`useMediaThumb.js:24-33`, `ShopImage.vue:101-113`).
   - The gateway puts the requesting tenant's uuid in front of the path (`FileManagerACL.php:84-86`), so a reseller always reads from its own folder.
   - The disk is fixed in each component (`CategoryIcon.vue:17`, `Box.vue:26`, `Option.vue:26`, `ShopBoops.vue:116/220/251`).
5. **After a plugin sync** (any supplier):
   - The gateway runs `SupplierSync::afterSync` (`PluginController.php:111`, `SupplierSync.php:114-128`).
   - That calls `ResellerCopies::refresh`, which calls the categories service's `resyncResellers` (`CategoryController.js:2148-2363`).
   - `ref_media` always takes the producer's value.
   - `media` takes it only when the reseller's copy has no picture (`:2196-2203`, `:2271`, `:2288`).
   - The files the copies now point to are then copied if missing.
6. **After a producer edit:** see gap (a).

## 2. Gaps

### (a) The producer changes a picture after adoption

What happens depends on what was edited:

| Producer edits | What the reseller's copy gets | File copied? | Result for the reseller |
|---|---|---|---|
| Category picture | Only `ref_media` (`CategoryController.js:1585`) | No | Keeps the old picture. The reference picture in the edit form is broken. |
| Box picture | Only `ref_media` (boxes service `BoxController.js:482`) | No | Same as category |
| Option picture | `media` **and** `ref_media`, plus name, slug and other fields (options service `OptionCategoryController.js:270-278`, `:341-359`; the update matches on `boops.ops.ref_option` with no tenant filter, `:348`) | No | The option points to a file that isn't in the reseller's folder. The shop tile is broken, and saving that option in the reseller's manager fails with a 422 from `MediaImageValidatorTrait` |
| Replaces a file under the same name | Nothing changes in the data | No. `ClonedMedia::copy` skips a file that already exists (`ClonedMedia.php:59`), and Probo's `media_store.store` does the same | Keeps the old file for good |
| Plugin sync with a new picture | `ref_media` only, unless the copy has no picture (`:2271`) | Only for copies that had no picture | A copy made while the producer already had a picture never gets the new one |

Reproduction, on staging, with a producer tenant P and a reseller tenant R:

1. As P, give a category, one of its boxes and one of its options a picture. Share the category.
2. As R, add P's category through the add-product wizard. Check that the three pictures show.
3. As P, replace all three pictures with new ones.
4. As R, open the category:
   - The category and box still show the old pictures, and the reference pictures in the edit forms are broken.
   - The option tile is broken.
   - Saving the option answers 422.
5. As P, upload a new file under an existing picture's name. As R, the old file keeps showing.

### (b) An API producer's category is adopted

- **Probo:** the plugin stores the product pictures on the category and the value pictures on the options. It doesn't store box pictures, and Probo sent none in the configure steps checked.
  - It writes under `<categories|boxes|options>/<record id>/<file name>`, and only on records without a picture (`plugins/probo/services/mapper.py:1217-1255`, `sync.py:176-180`).
  - The clone and every later sync copy the files to the reseller as described in section 1.
  - Probo's option pictures are SVG. The thumbnail route reads every file with the image library (`gateway/app/Foundation/Media/FileManager.php:686`), which doesn't read SVG, so those tiles are expected to answer 422 ("Could not generate a thumbnail"). To confirm on staging.
- **All other plugins** write `media: []` when a record is created, so the reseller gets no picture. A producer can only add one by hand, and that runs into gap (a).

Reproduction:

1. As R, add a Probo category such as flyers. Category pictures should show, and option tiles should fail if they are SVG.
2. Do the same with a DWD, Flyeralarm or De Groot category. No pictures should show.

### (c) The old link path

`POST suppliers/{id}/categories/{slug}/link` lived in the assortments service, which was deleted on 26 Nov (746a1b12e). It isn't reachable any more. What's left is dead code that can go:

- the gateway route `routes/tenant/api.php:628`
- `Services/Suppliers/SupplierCategoryService.php:152`, which would now get a 404 from the categories service
- the `producer` branch in `useCategoryCreation.js:89-91`, which the producer flow never runs because it skips step 2 (`stores/productWizard.js:110`)

### (d) The three suspected bugs

1. **Confirmed.** The option's `ref_media` is filled from `media`: `gateway/app/Http/Resources/Categories/PrintBoopsResource.php:217`, `'ref_media' => optional($option)['media']`. The box, at line 167, uses `ref_media` correctly.
2. **Fixed.** The shop option tiles now all use `disk="assets"` (`ShopBoops.vue:220`, `:251`), since portal fbc4b8dae on 19 Nov.
3. **Confirmed.** Producer tiles use the raw media path as the picture link: `components/marketplace/ProducerCategoryTile.vue:26-31`, fed by `ProducerCategoryPicker.vue:251` (`category.media?.[0] || findCategoryImage(category)`).
   - The same happens in `ProductFinderCategoryCard.vue:70-72`, `ProductFinderCategoryListItem.vue:31-33` and `AddBoopsSidePanel.vue:386-388`.
   - Now that Probo categories have pictures, these tiles show a broken picture instead of the stock one.
   - A thumbnail link wouldn't help on its own either, because the path belongs to the producer's folder, not the viewer's.

### (e) Other findings

- **Security.** The cross-tenant read `tfi` in `gateway/app/Http/Requests/FileManager/RequestValidator.php:152-160` swaps the tenant in the path for whatever `tfi` says, and `authorize()` returns `true` (`:27-30`).
  - It is used by `download`, `thumbnails` and `preview`, on every disk in the file-manager list, `carts` included.
  - Resellers can see producer uuids (`ref_supplier_id` in `PrintBoopsResource.php:54`).
  - Nothing calls `tfi` today. It needs an access check, or it should be removed, before any direction relies on it.
- `CategoryController::show` (gateway, `:159-168`) silently removes category pictures whose file is missing from the viewer's folder, but only while `ref_media` is empty.
- The marketplace's `image` field isn't filled by the backend. The portal sets it to a stock picture bundled with the portal (`useCategoryImage.js` `findCategoryImage`, for example `/img/categories/flyers.webp`).

## 3. Picture data per supplier API

| Supplier | Category / product | Box | Option value | Use and hotlinking | Our plugin on dev |
|---|---|---|---|---|---|
| Probo (Connect v2) | `GET /products/{code}` → `images[]` (`uri`, `name`, `type`, `order`): JPEG links on `cdn.print-uploader.com` | none | `POST /products/{code}/configure` → `children[].images[]`: SVG links on the same CDN | Open without login, and with a foreign Referer. No terms in the docs. | Stores category and option pictures |
| De Groot | `GET /articles` → `image`: a PNG link on `shop.grootsgedrukt.nl` | none | each value: `icon` (PNG) and `svg` (`api.grootsgedrukt.nl/tools/svg/icons/<id>.svg`) | Open without login, and with a foreign Referer. The docs need a login, so the terms weren't read. 9 of 32 picture links are dead on the acceptance host. | Reads `icon` and `svg`, then drops them (`degroot/services/mapper.py:140-141`). Ignores `image`. |
| DWD / Printdeal | `featuredImageUrl` on `GET /v3/products` and `/v3/products/{sku}`: a JPEG or PNG on `images.ctfassets.net` (all 400 products on page 1 have one) | none | none (attributes have names and translations only) | Open, with `access-control-allow-origin: *`. No terms in the docs. | Ignores it (`dwd/services/mapper.py:2334`) |
| Flyeralarm | `GET /{cc}/v2/catalog/groups/{id}` → `image`: a JPEG on `www.flyeralarm.com/assets/...` | none | none; their FAQ says option icons aren't in the API (an asset library is available on request) | Open without login, and with a foreign Referer. No terms in the spec. | Ignores it |
| Print.com | none in the API | none | none (`summary_image` is an id for their own configurator picture, not a link) | Their "Product images" page allows only copies we host ourselves: no loading or proxying from their CDN, no bulk export, and scraping their web app gets the account blocked | Nothing |
| Saxoprint (SRI v3) | none seen | none seen | none seen | n/a | Nothing. The main swagger is behind a login and wasn't read. The live answers for product groups and configurations hold only ids. |
| Cartim | none | none | none | n/a | Nothing (the spec has 4 operations and no picture field) |

For Print.com, Saxoprint and Cartim, the only way to get pictures is a producer uploading them by hand, which is the local-producer flow and gap (a).

## 4. Directions

### A. Each plugin stores its own pictures (Probo's way, copied to DWD, Flyeralarm and De Groot)

Copy `media_store.py`, the rclone install and the rclone config mount into each plugin, and call it from each sync.

- **Pros:**
  - Proven on Probo.
  - Pictures exist as soon as the sync ends.
  - No gateway change.
- **Cons:**
  - The same module in four plugins.
  - Every plugin image installs rclone (`curl | bash` at build time).
  - Every plugin container gets write access to the bucket, through an rclone config mounted from a ConfigMap rather than a Secret.
  - Option pictures need a PNG conversion in each plugin.
- **Storage and security:** one copy per supplier plus one per reseller copy. Bucket keys in four more containers.
- **Effort:** about 3 days.
  - Wiring: 0.5 day per plugin.
  - Docker and k8s for dev and prod: 0.25 day per plugin.
  - Staging test: 1 day.

### B. Like A, with one shared Python module

The plugin CI builds every image with only the plugin's folder as the build context (`docker build -f probo/Dockerfile ./probo`), so sharing a module means:

- changing 14 workflow files, 7 Dockerfiles and the local compose file
- adding the shared folder to every workflow's path trigger

- **Pros:** one module.
- **Cons:**
  - A CI change that touches every plugin's build.
  - The keys and rclone stay in every container.
- **Effort:** about 5 days.

### C. The gateway stores supplier pictures (PHP, once)

- **What changes in the plugins:** each one writes the supplier's picture link on the record and stores no files. Probo can stay as it is, because both sides only fill records without a picture.
- **What changes in the gateway:** a new step in `SupplierSync::afterSync`, run before `ResellerCopies::refresh` and queued so a sync request doesn't wait on downloads. For each synced record with a link and no picture, it:
  1. downloads the file
  2. checks it's an image, using the same image library as `MediaImageValidatorTrait`
  3. converts SVG to PNG
  4. stores it on the `assets` disk with Probo's path scheme
  5. sets `media`

  The existing `ResellerCopies` step then copies the files to resellers unchanged.
- **What changes in the categories service:** it needs a narrow way to set `media` on a supplier category, box and option. The general category update resets `additional` to `[]` and can't be reused for this.
- **Pros:**
  - One implementation for all suppliers.
  - The bucket keys stay where they already are.
  - No rclone.
  - The image check and SVG conversion live in one place.
  - Works with Reymon's `ResellerCopies` as it is.
- **Cons:**
  - Downloads run in the gateway queue.
  - Pictures appear one queue run after the sync, not during it.
  - A new categories-service endpoint.
- **Storage and security:** same storage as A. No new places with bucket keys. Files are public, like all media on the `assets` disk today.
- **Effort:** about 4 days.
  - Gateway service and queued job: 1.5 days.
  - Categories-service endpoint: 1 day.
  - Plugin links for DWD, Flyeralarm and De Groot: 0.75 day. PR #527's link-reading parts can be reused; its storage part isn't needed.
  - Staging test: 0.75 day.

### D. Resellers read the producer's files instead of copies

Fix `tfi` with a real access check (the reader holds a copy of one of the owner's categories), and have the portal ask for the owner's file wherever a copied picture is shown.

- **Pros:**
  - One file per picture.
  - A producer's change shows to every reseller at once, so gaps (a) and the same-name case go away.
- **Cons:**
  - Portal changes in every component that shows a picture, which is out of scope for this card.
  - Cross-tenant reads are a security-sensitive area.
  - The thumbnail cache key must include the owner.
  - A reseller's own replacement picture must still win over the producer's.
- **Effort:** about 6–8 days, including the portal.

### E. Store the supplier's link as is

Relax `MediaImageValidatorTrait` and let the portal show external links.

- **Rejected:**
  - Print.com forbids it, although it has no API pictures anyway.
  - De Groot's acceptance host has dead links.
  - We'd depend on the supplier's CDN.
  - `media` would hold two kinds of value.
  - Every renderer in the portal would need changing.
- **Effort:** about 3 days.

### Fixes needed whichever direction is chosen

| # | Fix | Effort |
|---|---|---|
| F1 | When a producer changes a category, box or option picture, copy the new files to every reseller copy that still follows the producer. Use `ClonedMedia::copy` from the gateway after the update. | 2 days |
| F2 | A reseller copy whose `media` still equals the producer's old picture follows the producer. Refresh its `media` on sync and on edit, not only when it's empty. | 1 day |
| F3 | Give a replaced picture a new path, for example a short content hash in the file name, so a copy or a cache never keeps the old file | 0.5 day |
| F4 | The options service must not overwrite a reseller's option picture with a path that isn't in the reseller's folder, and its clone update needs a tenant filter (`OptionCategoryController.js:278`, `:348`). This can merge with F1. | 0.5 day |
| F5 | `PrintBoopsResource.php:217`: option `ref_media` should read `ref_media` | 0.1 day |
| F6 | Producer and product-finder tiles: show stored pictures through the thumbnail route with the right owner, or keep the stock picture | 1 day |
| F7 | `tfi`: add an access check or remove it | 0.5–1 day |
| F8 | Remove the dead `/link` route, service method and portal branch | 0.25 day |

## 5. Recommendation

Go with **direction C plus F1–F3**.

- It keeps what Reymon built and adds to it: Probo's path scheme, the rule that only empty pictures are filled, and `ResellerCopies`.
- It stores the pictures that DWD, Flyeralarm and De Groot already send, in one place, with no new holders of bucket keys.
- F1–F3 close the edit and refresh gaps that copying alone doesn't solve. D would close those gaps more completely, but it needs portal work and a secure cross-tenant read, so it fits better as a later step if storage use ever becomes a concern.

Follow-up cards:

1. **Gateway: store supplier pictures after a sync**, direction C, including the SVG to PNG conversion. 1.5 days.
2. **Categories service: set a picture on a supplier category, box and option** without the side effects of the general update. 1 day.
3. **Plugins: send picture links**:
   - DWD `featuredImageUrl`
   - Flyeralarm group `image`
   - De Groot article `image` and option `icon`

   0.75 day.
4. **Copy pictures to reseller copies when a producer edits them**: F1 and F4. 2.5 days.
5. **Refresh copies that follow the producer, and give replaced pictures a new path**: F2 and F3. 1.5 days.
6. **Security: access check on `tfi`**, F7. 0.5–1 day. This one should go first.
7. **Bug: option `ref_media` in `PrintBoopsResource`**, F5. 0.1 day.
8. **Portal: producer and product-finder tiles use the raw media path**, F6. 1 day.
9. **Cleanup: dead `/link` path**, F8. 0.25 day.

Card 1 also covers Probo's SVG option pictures if Probo moves to C later. Until then, Probo needs the same conversion in its plugin for its option tiles to show.


# Building a feed export

Use this when the shop has no feed yet, or when an export is so broken that rewriting it is cheaper than fixing rule by rule. The rule ids in brackets are what feed-lint reports when the point is missed. Check the finished output with feed-lint as SKILL.md describes.

## Before you write code

- **Which feeds**: Google Merchant (also read by Meta catalogs, which accept the same RSS format) and Ceneo are different files. Build one product query and two writers, not two queries.
- **One row per variant**: a product with sizes or colors becomes one item per variant. Find where the variants live (a variants table, an attribute matrix) before you touch the writer.
- **Source of each field**: list where title, description, price, sale price, stock, brand, GTIN and images come from. Missing data is reported to the user, never invented.

## Shared rules for both writers

- **Ids** are stable and unique per variant: the variant SKU or `productId-variantId`. Never a database row number that changes on reimport, never the product id for every variant [`google/duplicate-id`, `ceneo/duplicate-id`]. Joins on categories, images or warehouses repeat rows: group or deduplicate before writing.
- **Prices** are written with a dot and 2 decimals from the stored number, never through locale formatting (`number_format` with a comma, `toLocaleString`, `Intl.NumberFormat`) [`google/price-format`, `ceneo/price-format`]. Prices for Poland and the EU include VAT.
- **Text** is plain: strip HTML from titles, decode entities, collapse whitespace, cut at the limit on a word boundary (Google title 150, description 5000; Ceneo name 150). No promotional additions in titles (`darmowa dostawa`, `-50%`, `!!`) [`google/promo-text`, `ceneo/name-promo`] and no all-caps titles [`google/all-caps`].
- **URLs** are absolute `https` links to the variant (with the variant preselected) and to real image files. Percent-encode spaces and non-ASCII characters in image paths [`google/image-url-ascii`].
- **GTIN and EAN** come only from a field that holds real barcodes. Validate the check digit before writing and leave the field out when it fails [`google/gtin-checksum`, `ceneo/ean`]. Never generate or guess one.
- **XML**: write with a streaming writer (`XMLWriter` in PHP, a stream or `xmlbuilder2` in Node) and real escaping, never string concatenation. Remove control characters that are invalid in XML 1.0 [`xml/parse`].
- **Scale**: read products in chunks (`chunkById`, cursors) and write to a file from a queued job or a cron, then serve the file. A feed built on each request times out on large catalogs and loads the database every time Google or Ceneo fetches it. Serve it with `Content-Type: application/xml; charset=utf-8`.

## Google Merchant (RSS 2.0)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:g="http://base.google.com/ns/1.0">
  <channel>
    <title>Shop name</title>
    <link>https://shop.example</link>
    <description>Product feed</description>
    <item>
      <g:id>SHIRT-LINEN-M</g:id>
      <g:item_group_id>SHIRT-LINEN</g:item_group_id>
      <g:title>Linen shirt, natural, size M</g:title>
      <g:description>Shirt made of washed linen, regular fit.</g:description>
      <g:link>https://shop.example/linen-shirt?size=M</g:link>
      <g:image_link>https://shop.example/img/linen-shirt.jpg</g:image_link>
      <g:availability>in_stock</g:availability>
      <g:price>229.00 PLN</g:price>
      <g:sale_price>189.00 PLN</g:sale_price>
      <g:sale_price_effective_date>2026-11-27T00:00:00+01:00/2026-12-01T23:59:59+01:00</g:sale_price_effective_date>
      <g:brand>Lumen</g:brand>
      <g:gtin>5901234123457</g:gtin>
      <g:condition>new</g:condition>
      <g:color>natural</g:color>
      <g:size>M</g:size>
    </item>
  </channel>
</rss>
```

- **Required** in every item: `g:id`, `g:title`, `g:description`, `g:link`, `g:image_link`, `g:availability`, `g:price` [`google/missing-*`]. Send `g:condition` too: Google requires it for used and refurbished items.
- **Price** is `<number> <ISO 4217 code>`: `229.00 PLN`, not `229,00 zł`. `g:price` is the regular price and `g:sale_price` the lower current price, in the same currency [`google/sale-price`]. Give a time-limited promotion a `g:sale_price_effective_date` as `start/end` in ISO 8601 [`google/sale-date`].
- **Availability** maps from stock: more than 0 is `in_stock`, 0 is `out_of_stock` (keep the item instead of removing it when it comes back). `preorder` and `backorder` need `g:availability_date` [`google/availability-date`]. Only these four values, with underscores [`google/availability-value`].
- **Identifiers**: `g:gtin` when the product has a barcode, otherwise `g:brand` with `g:mpn`, otherwise `g:identifier_exists` = `no` for own-brand and handmade goods [`google/identifiers`]. Leave `g:brand` out instead of writing `N/A` or `Generic` [`google/brand-placeholder`].
- **Variants** share `g:item_group_id` (the parent product), and each one differs by the attributes that vary (`g:color`, `g:size`, `g:material`, `g:pattern`). `g:color` is a color name a shopper understands, not an internal id or hex code [`google/color-value`].
- **Images**: up to 10 `g:additional_image_link` [`google/additional-images-count`], the main image without text overlays or watermarks.
- **Apparel** sold in some countries (including Germany, France, the UK and the US) also needs `g:gender`, `g:age_group`, `g:color` and `g:size`. feed-lint does not check category-specific requirements yet, so read the specification for the target countries.

## Ceneo (XML offers)

```xml
<?xml version="1.0" encoding="utf-8"?>
<offers xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="1">
  <o id="SHIRT-LINEN-M" url="https://shop.example/linen-shirt?size=M" price="189.00" avail="1" stock="12" basket="1">
    <cat><![CDATA[Moda/Odzież męska/Koszule]]></cat>
    <name><![CDATA[Koszula lniana naturalna, rozmiar M]]></name>
    <imgs>
      <main url="https://shop.example/img/linen-shirt.jpg"/>
      <i url="https://shop.example/img/linen-shirt-back.jpg"/>
    </imgs>
    <desc><![CDATA[<p>Koszula z pranego lnu, krój regularny.</p>]]></desc>
    <attrs>
      <a name="Producent"><![CDATA[Lumen]]></a>
      <a name="Kod EAN"><![CDATA[5901234123457]]></a>
      <a name="Rozmiar"><![CDATA[M]]></a>
    </attrs>
  </o>
</offers>
```

- **Root** `<offers version="1">` [`ceneo/version`], encoding UTF-8 stated in the XML declaration [`ceneo/encoding-missing`].
- **Offer attributes**: `id`, `url`, `price` and `avail` are required [`ceneo/missing-*`]. `price` is the current price a buyer pays, with a dot. `stock` is a whole number. `basket="1"` only when the shop takes orders through Ceneo's cart.
- **avail** is a code, not a stock count: `1` ships within 24 hours, `3` within 3 days, `7` within a week, `14` within 2 weeks, `90` on order, `99` no information, `110` preorder [`ceneo/avail-value`]. Map it from stock and the shop's shipping time.
- **Elements**: `<cat>`, `<name>`, `<imgs>` with one `<main>` [`ceneo/main-image`], `<desc>` and `<attrs>` in every offer [`ceneo/missing-*`]. Wrap text in CDATA.
- **Category** is the shop's own full path with `/` (`Moda/Odzież męska/Koszule`), never a temporary one like `Promocja` or `Nowości` [`ceneo/cat-generic`].
- **Description** allows only `p`, `h2`, `h3`, `br`, `ol`, `ul`, `li`, `i`, `b`, `strong`, `em`, inside CDATA [`ceneo/desc-html`, `ceneo/desc-cdata`]. Strip `style`, `div`, `span` and images.
- **Attributes**: `Producent` or `Marka` [`ceneo/brand`], `Kod EAN` when it is valid, and the attributes that tell variants apart (`Rozmiar`, `Kolor`). Each name once per offer [`ceneo/attr-duplicate`].
- **GPSR**: when attributes point to a responsible producer or person, the matching entry must exist in `<responsibleProducers>` or `<responsiblePersons>` in the same file [`ceneo/gpsr-reference`].

## Hand over

- The feed URLs and how often the file is rebuilt.
- What feed-lint reports on the first full output, with the errors at zero.
- Data the shop is missing (no GTINs, no brand, products without images), as a list for the owner, with the number of products each gap affects.

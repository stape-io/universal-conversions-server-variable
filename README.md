# Universal Conversions Variable for Google Tag Manager Server Container

The **Universal Conversions Variable for Google Tag Manager Server container** turns an array of products into the parameters that each advertising or analytics platform expects, such as the product array, the list of Product IDs, the total value or the number of items.

It currently supports the following platforms:

- Meta Conversions API
- Google Analytics 4
- TikTok Events API
- X (Twitter) Conversion API
- Microsoft Advertising UET Conversion API
- Klaviyo Events API
- Snapchat Conversions API
- Google Ads Offline Conversions
- Pinterest Conversions API
- Rakuten Advertising
- Reddit Conversions API
- OpenAI (ChatGPT Ads) Conversions API
- Generic, for any other destination (returns the items with the rebuilt Product ID, or an array of Product IDs)

## How to use

1. Choose the **Platform** and the **Parameter to return**. Each variable returns one parameter, so create one variable per parameter.
2. Fill the **Input Array** with an array of product objects, such as an Event Data variable that reads `items`. If the event comes with GA4 items, check **Use GA4 items from Event Data** instead.
3. In **Input Array Keys**, enter the name of each key in the product objects, e.g. `item_id` or `price`. Only the keys that the chosen parameter needs are shown.
4. Use the variable in the matching field of the platform's tag.

Total values are the sum of price × quantity. Discounts are not included, so calculated totals are not recommended for purchase events. In total values and item counts, an item with no quantity counts as 1.

### GA4 items

**Use GA4 items from Event Data** reads the `items` Event Data parameter instead of the Input Array. It uses the keys `item_id`, `item_name`, `price`, `quantity`, `item_brand` and `item_category` to `item_category5`, so the fields for those keys are hidden. If the output needs a currency, it is taken from the first item's `currency` or from the `currency` Event Data parameter.

With this option on, the **Google Analytics 4** **items** parameter returns the items unchanged, with all their keys. Only the Product ID is replaced, and only when the additional Product ID Key, the Shopify Product Feed format or the Item ID Builder is enabled. Additional/Optional Parameters are not applied in this case.

### Other options

- **Use an additional Product ID Key** reads the Product ID from a second key first. The Product ID Key is used when the item has no value there.
- **Format Product ID in Shopify Product Feed format** returns `shopify_{Market Code}_{Product ID}_{Variant ID}` when the item has both IDs. For stores with several markets, or for other formats, use the [Item ID Builder](#item-id-builder) instead.
- **Additional/Optional Parameters** adds other item keys, such as a brand or a variant, to each output item. The section is shown only for the parameters that support it.
- **Return stringified JSON**, in **Output Formatting Options**, returns the output as a JSON string.

## Item ID Builder

The Item ID Builder replaces the Product ID of each item with text built from a pattern. Use it when the IDs in the ecommerce data differ from the IDs in a product feed. For example, Shopify feeds in Google Merchant Center use the format `shopify_<market>_<product>_<variant>`.

It works with every platform, and its section is shown only for the parameters that contain Product IDs.

### Setup

1. In the **Item ID Builder** section, check **Build Product ID from a pattern**.
2. Write the **ID Pattern**. A name in curly braces is a token, e.g. `{item_id}`. All other text is copied as written.
3. If needed, define tokens in **Pattern Variables**, or fill one token from a hostname lookup table.
4. Choose what happens when a token has no value.

### Token values

The name of a token decides where its value comes from. The first match in this list is used:

1. `{id}` is the original Product ID, read with the Product ID Key (or the Additional Product ID Key, if enabled). The name `id` is reserved, so Pattern Variables don't accept it.
2. The **Token Name** of the hostname lookup gives the value found in the lookup table.
3. A **Pattern Variables** row with the same Token Name gives the text or GTM variable in its Value column when the Source is **Value**. When the Source is **Item key**, the Value column holds the name of the item key to read.
4. Any other name is read as an item key. A dot reads a nested key: `{dimensions.size}` reads `size` inside `dimensions`.

If the matching source has no value, the token counts as missing, and the rest of the list is not tried. A pattern with no tokens is treated the same way. The rebuilt ID is always a string.

### Options

- **Fill a token from a hostname lookup table** is for stores with one domain per market.
  - The hostname of the `page_location` Event Data parameter is looked up. To use another one, enter a hostname or a URL in **Hostname (optional)**.
  - Upper and lower case, and a leading `www.`, make no difference.
  - **Default Value** is used when no row matches, or when the matching row has no Token Value.
- **Strip Shopify GID prefixes**, on by default, turns `gid://shopify/ProductVariant/9002` into `9002`. It also applies to an original Product ID that is kept because a token is missing.
- **If a token is missing or empty** either keeps the original Product ID or tries a **Fallback ID Pattern**. If the fallback pattern also has a missing token, the original Product ID is kept.

### Example

A Shopify store sells in France on `www.example.fr` and in Italy on `example.it`. Its Merchant Center feeds use IDs like `shopify_FR_501_9002`. The variable has these settings:

| Field | Value |
| --- | --- |
| Use GA4 items from Event Data | checked |
| ID Pattern | `shopify_{market}_{item_id}_{variant}` |
| Pattern Variables | Token Name `variant`, Source **Item key**, Value `item_variant` |
| Hostname lookup | Token Name `market`, rows `example.fr` = `FR` and `example.it` = `IT` |
| If a token is missing or empty | **Use a fallback pattern**: `shopify_{market}_{item_id}` |

A purchase on `https://www.example.fr/checkout` has these items:

```json
[
  { "item_id": "501", "item_variant": "gid://shopify/ProductVariant/9002", "price": 25 },
  { "item_id": "502", "price": 40 }
]
```

The second item has no `item_variant`, so the fallback pattern builds its ID. The output depends on the parameter to return:

- **Generic**, **items** returns the same items, with `item_id` set to `shopify_FR_501_9002` and `shopify_FR_502`.
- **Generic**, **ids** and **Meta**, **content_ids** return `["shopify_FR_501_9002", "shopify_FR_502"]`.

### Recipes

- **Rebuilt IDs for every tag.** Choose **Generic**, return **items** and check **Use GA4 items from Event Data**. Then use the variable in a Transformation that overwrites the `items` Event Data parameter, so every tag that reads `items` sends the rebuilt IDs.
- **Same prefix for every ID.** The pattern `EU-{id}` turns `501` into `EU-501`. No Pattern Variables are needed.
- **Market sent with the event.** Instead of the hostname lookup, add a Pattern Variables row with Token Name `market`, Source **Value** and Value `{{Event Data - market}}`.
- **Meta catalog matching.** Choose **Meta** and return **content_ids** or **contents**, with the same builder settings in both variables.

## Credits

The Item ID Builder is based on an idea by **Viktor Sennton**, Senior Paid Media & Measurement Specialist at AdRelevance. It was one of the winning ideas of the Stape Relay 2026 GTM Templates Competition.

## Open Source

The **Universal Conversions Variable for Server GTM** is developed and maintained by [Stape Team](https://stape.io/) under the Apache 2.0 license.

### GTM Gallery Status
🟢 [Listed](https://tagmanager.google.com/gallery/#/owners/stape-io/templates/universal-conversions-server-variable)

# Request Parameters

| Feature Flag                         | Meaning | Values             | Default |
| --------                     | ------- | -------            | ------- |
| ?geourouting=off             |         |                    |         |
| ?martech=off                 |         |                    |         |
| ?mep=off                     |         |                    |         |
| ?promo=off                   |         |                    |         |
| ?target=off                  |         |                    |         |
| ?env=stage                   |         |                    |         |
| ?commerce.env=stage          |         | stage, prod        | prod    |
| ?commerce.landscape=DRAFT    |         | DRAFT, PUBLISHED   |PUBLISHED|
| ?mas.preview=on              |show published/unpublished M@S cards content | off/false for published content, on/true for unpublished    | aem.page/www.stage.adobe.com - on (only if there is no mas-io-url present!), rest - off        |
| ?mas-io-url=https://...      | use custom IO workspace | if you add mas-io-url, preview won't work! (mas.preview=on won't be active)    |         |

# Feature Flags (metadata)


| Request Parameter           | Meaning | Values             | Default |
| --------                    | ------- | -------            | ------- |
| checkout-client-id          |  Merch CTA 'cli' parameter, except 3in1 modals       | creative, mini_plans, doc_cloud etc   |         |
| m7-checkout-client-id       |         |   acom_biz etc                 |         |
| mas-ff-3in1                 |         |   on/off                 |   on      |
| mas-ff-annual-price         |         | any value - enabled,empty-disabled      |       |
| mas-ff-defaults         | Enables new default values for commerce flags : tax, old, seat, exclusive       | on/off      |       |
| mas-ff-copy-cta         | Add Copy to Clipboard button next to every commerce CTA on the page       | on/off      |  off |
| mas-geo-detection         | Check geo locale for lang first page [#4725](https://github.com/adobecom/milo/pull/4725/files)   | on/off      | off |
| mas-ff-mas-deps         | Load mas code from mas repository of from milo. On for mas.   | on/off      | off |



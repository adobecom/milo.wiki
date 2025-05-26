# Feature Flags (metadata)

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

# Request Parameters
| Request Parameter           | Meaning | Values             | Default |
| --------                    | ------- | -------            | ------- |
| ?mas.preview=on             |show published/unpublished M@S cards content | off/false for published content, on/true for unpublished    | aem.page/www.stage.adobe.com - on, rest - off        |

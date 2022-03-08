# API Documentation <a href="https://medicineforukraine.org"><img align="right" width="160" src="./.img/logo.svg" /></a>

This page details the various commands you can use with the *Medicine for Ukraine REST API*.
The API provides you with access to the underlying data sources (e.g., spreadsheet and database).

## API Calls

### `/languages/`

| **Supported Methods** | `GET` |
|-----------------------|-------|
| **Return Codes**      | `200` |

Returns a list of **language codes** that have been defined in the spreadsheet that can be used in the Medicine for Ukraine interface.

#### Example Usage

```bash
$ curl https://url-to-api-server/languages/
```

```json
{"language_codes":["EN","UA","ES","PL","FR","NL","CZ","RO"]}
```

### `/countries/`

### `/countries/address/<str:country_code>/`

### `/items/<str:df_str>/<str:country_code>`

### `/links/<str:df_str>/<str:country_code>/<int:item_index>/`
# API Documentation <a href="https://medicineforukraine.org"><img align="right" width="160" src="./.img/logo.svg" /></a>

This page details the various commands you can use with the *Medicine for Ukraine REST API*.
The API provides you with access to the underlying data sources (e.g., spreadsheet and database).

## API Calls

### `/languages/`

| **Property**          | **Value** |
|-----------------------|-----------|
| **Supported Methods** | `GET`     |
| **Parameters**        | N/A       |
| **Return Codes**      | `200`     |


Returns a list of **language codes** that have been defined in the spreadsheet that can be used in the Medicine for Ukraine interface.

#### Example Output

The following JSON response is returned if everything works as expected. In the example below, eight language codes have been returned.

```json
{"language_codes":["EN","UA","ES","PL","FR","NL","CZ","RO"]}
```

### `/countries/`

| **Property**          | **Value** |
|-----------------------|-----------|
| **Supported Methods** | `GET`     |
| **Parameters**        | N/A       |
| **Return Codes**      | `200`     |

Returns a list of **country information** for which we have at least one online shop link that delivers to the given country.

#### Response Structure

A JSON array, consisting of a series of objects comprised of:

- **`code`**, representing the country code (string);
- **`name`**, the full display name (in English) of the country; and
- **`flag_url`**, the URL of the country's SVG flag representation.

Note `flag_url` does not provide a full path to the static file's location; append `flag_url` to this path in your implementation.

#### Example Output

The following JSON response is returned if everything works as expected. In the example below, two countries have been returned.

```json
[
  {
    "code": "PL",
    "name": "Poland",
    "flag_url": "poland.svg"
  },
  {
    "code": "ES",
    "name": "Spain",
    "flag_url": "spain.svg"
  }
]
```

### `/countries/address/<str:country_code>/`

| **Property**          | **Value**      |
|-----------------------|----------------|
| **Supported Methods** | `GET`          |
| **Parameters**        | `country_code` |
| **Return Codes**      | `200`          |

Returns one or more addresses associated with a country, as given by the `country_code` parameter.

#### Response Structure

A JSON array, consisting of a series of objects comprised of:

- **`address_lines`**, a multi-line string (with linebreaks denoted by `\r\n`) representing a mailable address.

#### Example Output

The following JSON response is returned if everything works as expected. In the example below, the country `Poland` has one active address associated with it; this is listed.

```json
[
  {
    "address_lines": "Address Line 1\r\nAddress Line 2\r\nPOLAND"
  }
]
```

### `/items/<str:df_str>/<str:country_code>/`

| **Property**          | **Value**                |
|-----------------------|--------------------------|
| **Supported Methods** | `GET`                    |
| **Parameters**        | `df_str`, `country_code` |
| **Return Codes**      | `200`                    |

### `/links/<str:df_str>/<str:country_code>/<int:item_index>/`

| **Property**          | **Value**                              |
|-----------------------|----------------------------------------|
| **Supported Methods** | `GET`                                  |
| **Parameters**        | `df_str`, `country_code`, `item_index` |
| **Return Codes**      | `200`                                  |
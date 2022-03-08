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

Returns a series of unique *items* that have been provided in the spreadsheet.
Requires the user to specify what sheet to use (`df_str`) and the country for which items are to be delivered (`country_code`).

#### Response Structure

A JSON object, consisting of a series of objects comprised of:

- **`df_str`**, a duplicate of the sheet type used;
- **`count`**, representing the number of items returned; and
- **`items`**, a JSON array representing the unique items.

Note that the length of the `items` array equals the value specified by `count`.

Each item object in the `items` array consists of:

- **`row_number`**, the (semi-)unique identifier for the item as taken from the spreadsheet;
- **`item_names_by_language`**, a further JSON object with different language translations for the item (see `/languages/`);
- **`is_high_priority`**, a boolean indicating whether the item has been marked as high priority or not in the spreadsheet;
- **`number_ordered`**, an integer representing the number that have been ordered, as marked in the spreadsheet; and
- **`number_needed`**, an string or integer representing the value from the `Required` field in the spreadsheet.

Note that for `number_ordered` and `number_needed`, values may not be supplied: if this is the case, the item's value for one or both of these fields will be `null`. `is_high_priority` is determined by the value of the `Priority` field; if `High`, this is `true`. Some language translations may be unavailable, too. If a language translation is unavailable, `null` is returned.

#### Example Output

The example output below lists two items for the country specified (`NL`): bandages and tactical glasses.

```json
{
  "items": [
    {
      "row_number": 5,
      "item_names_by_language": {
        "EN": "bandage israelienne",
        "UA": "Ізраїльські бандажі 4\", 6\", 12\"",
        "ES": "Vendaje de emergencia israeli",
        "PL": "Israeli Battle Bandages",
        "FR": "bandage israelienne",
        "NL": "Israëlische verband",
        "CZ": "Izraelský tlakový obvaz",
        "RO": ""
      },
      "is_high_priority": false,
      "number_ordered": 51,
      "number_needed": null
    },
    {
      "row_number": 29,
      "item_names_by_language": {
        "EN": "tactical glasses",
        "UA": "Окуляри тактичні",
        "ES": " lentes táctico ",
        "PL": "okulary taktyczne",
        "FR": "Lunettes tactiques",
        "NL": "",
        "CZ": "taktické brýle",
        "RO": ""
      },
      "is_high_priority": false,
      "number_ordered": "",
      "number_needed": null
    }
  ],
  "df_str": "meds",
  "count": 2
}
```

### `/links/<str:df_str>/<str:country_code>/<int:item_index>/`

| **Property**          | **Value**                              |
|-----------------------|----------------------------------------|
| **Supported Methods** | `GET`                                  |
| **Parameters**        | `df_str`, `country_code`, `item_index` |
| **Return Codes**      | `200`                                  |

Returns a series of *links* to online retailers, for a particular *item* (`item_index`). You must specify the country code (`country_code`) and source sheet (`df_str`).

#### Response Structure

A JSON object, consisting of a series of objects comprised of:

- **`df_str`**, a copy of the sheet identifier that was specified;
- **`country_code`**, a copy of the country code that was specified;
- **`count`**, the number of links returned; and
- **`links`**, a JSON array of link objects.

Each link object in the `links` array consists of the following.

- **`url`**, the URL to the online retailer's website showing the item in question;
- **`price`**, the manually curated price (in **EUR** for consistency) of the item; and
- **`last_checked`**, the date and time (in ISO format) of when the price was last checked.

Note that not all URLs will have had prices applied to them; `null` will be the value for `price` and `last_checked` if this is true. These values are provided so end users can gauge how much an item will cost from a given retailer without having to examine the link themselves.

#### Example Output

The example output below lists two links for gauze from Polish online shops. One item has been price checked; the other has not.

```json
{
  "links": [
    {
      "url": "https://www.paramedyk24.pl/opatrunek-celox-gauze.html",
      "price": 47.69,
      "last_checked": "2022-03-07T22:49:48Z"
    },
    {
      "url": "https://aedmax24.pl/pl/p/Opatrunek-hemostatyczny-Celox-Gauze-Z-Fold/345",
      "price": null,
      "last_checked": null
    }
  ],
  "df_str": "meds",
  "country_code": "PL",
  "count": 2
}
```
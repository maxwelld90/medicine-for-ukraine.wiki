# API Documentation <a href="https://medicineforukraine.org"><img align="right" width="160" src="./.img/logo.svg" /></a>

This page lists the different calls that the Medicine for Ukraine API supports. Example input/outputs are also provided. **Note the inclusion of the trailing slash - this is important!**

> Note that **country and language codes are the same**; they are context-dependent. For example, `pl` when referring to languages refers to the Polish language, whereas for a delivery location, `pl` represents Poland, the country.

> **All country and language codes are presented in lowercase**. This is to avoid issues with comparisons. Try to ensure that all codes are in lowercase in your implementation to avoid these problems!

> **Data retrieved from `/items/<uuid:recipient_id>/` and `links/<uuid:recipient_id>/<int:row_number>/` are cached on the server, and are periodically updated from the central data source (up to once an hour). This therefore means that changes made in the spreadsheets may not be reflected straight away. A manual refresh is possible; contact the developers for more information.**

* [`/countries/`](#countries) - Lists all countries currently present in the database.
* [`/languages/`](#languages) - Lists supported languages on the platform.
* [`/recipients/`](#recipients) - Lists all available recipients currently setup on the platform.
* [`/recipients/address/<uuid:recipient_id>/`](#recipient-address) - Returns the address for a given recipient.
* [`/items/<uuid:recipient_id>/`](#items) - Returns all of the items that are available from the given recipient's spreadsheet.
* [`/links/<uuid:recipient_id>/<int:row_number>/`](#links) - Returns all accessible links for a given item, denoted by the item's row number, and the recipient requesting it.

**Last Updated: 2022-04-04**

## <a id="countries"></a>`/countries/`

Returns all countries currently present in the system's database. Includes additional metadata for each country, such as the URL for the corresponding country's flag.

| **Property**          | **Value**    |
|-----------------------|--------------|
| **Supported Methods** | `GET`        |
| **Parameters**        | N/A          |
| **Querystrings**      | N/A          |
| **Return Codes**      | `200`, `500` |

### Example Output

This example provides a single country in the `countries` array.

```json
{
    "count": 1,
    "countries": [
        {
            "code": "pl",
            "names": {
                "en": "Poland",
                "pl": "Polska",
                "de": "Polski",
                "es": "Polska",
                "ua": null,
                "default": "Poland",
            },
            "flag_url": "pl.svg"
        }
    ]
}
```

### Standard `200` Response

#### `count`

An `integer`, representing the total number of countries listed in the `countries` array.

#### `countries`

An `array` of `country` objects (see below). Each object represents a country that is included in the system's database. Ordered by code in ascending order (i.e., `A`-`Z`).

#### <a id="country-object"></a>`country` Object

Represents a country.

##### `code`

A `string` representing the **code** of a country. Codes are short strings that identify a language (e.g., `pl` represents `Poland`), typically two characters in length. **These codes are always in lowercase; try to ensure that you use lowercase in your implementations to avoid issues.**

##### `names`

A further `object` representing the native names for the country in the respective languages that the system supports. Each key for the object should therefore be treated as a **language code**, with the value for the key/value pairing the string representation of the country's name in the given language. For example, for the country Spain, the value for the `es` key/value pairing will be `España`.

> Note that translations may be unavailable; if this is the case, the value will be represented with `null`. In the example above, the Ukrainian translation of Poland is not defined.

> A `default` translation is also available within the `names` object. This should only be used as a fallback, if a native translation is unavailable. This `default` option is guaranteed to be available.

##### `flag_url`

A `string` representing the filename of the country's flag, which is appended to the path `front/public/static/img/flags/` (in the repository).

### Server Error `500` Error

Other server errors can occur, such as database errors. These will be provided with the simple JSON response explaining what went wrong.

```json
{
    "message": "A key was not found.",
    "exception": "KeyError"
}
```

## <a id="languages"></a>`/languages/`

Returns all currently supported languages on the Medicine for Ukraine platform.

| **Property**          | **Value**    |
|-----------------------|--------------|
| **Supported Methods** | `GET`        |
| **Parameters**        | N/A          |
| **Querystrings**      | N/A          |
| **Return Codes**      | `200`, `500` |

### Example Output

```json
{
    "count": 5,
    "codes": [
        "en",
        "es",
        "de",
        "pl",
        "ua"
    ],
    "default": "en",
    "sitenames": {
        "en": "Medicine for Ukraine",
        "es": "Medicina para Ucrania",
        "de": "Medizin für die Ukraine",
        "pl": "Medycyna dla Ukrainy",
        "ua": "Медицина для України"
    }
}
```

### Standard `200` Response Breakdown

#### `count`

An `integer`, representing the total number of languages present.

#### `codes`

An `array` of `string`s, with each string representing the **code** of a supported language. Codes are short strings that identify a language (e.g., `en` represents `English`), typically two characters in length. **These codes are always in lowercase; try to ensure that you use lowercase in your implementations to avoid issues.**

#### `default`

A `string`, denoting the code for the **default language**. The default language is the language that is guaranteed to have a string representation for whatever is being shown (e.g., items, supplier names, etc.). This should be used as a safe fallback if a translation string for another language is unavailable.

#### `sitenames`

An `object`, representing the translation of the website's name, `Medicine for Ukraine`, in all supported languages. Keys for the nested object are the codes - again, always in lowercase.

### Server Error `500` Response

This status is returned if the server cannot locate the languages file for reading. This should not happen in normal deployment! The following body will be returned in this scenario.

```json
{
    "message": "The languages file was not found.",
    "exception": "FileNotFoundError"
}
```

## <a id="recipients"></a>`/recipients/`

Returns all currently active recipients setup on the platform.

> Recipients listed as `is_active` in the database are returned. Inactive recipients are ignored.

| **Property**          | **Value**    |
|-----------------------|--------------|
| **Supported Methods** | `GET`        |
| **Parameters**        | N/A          |
| **Querystrings**      | N/A          |
| **Return Codes**      | `200`        |

### Example Output

```json
{
    "count": 1,
    "recipients": [
        {
            "recipient_id": "04a01001-3ae8-4669-a858-27097e8dae2a",
            "names": {
                "en": "Olena",
                "es": null,
                "de": null,
                "pl": null,
                "ua": null,
                "default": "Olena"
            },
            "tagline": {
                "en": "Seeking medical equipment for injured troops",
                "es": null,
                "de": null,
                "pl": null,
                "ua": null,
                "default": "Seeking medical equipment for injured troops"
            },
            "requires_password": false,
            "contact_information": [
                {
                    "string": {
                        "en": "Telegram",
                        "es": null,
                        "de": null,
                        "pl": null,
                        "ua": null,
                        "default": "Telegram"
                    },
                    "url": "http://some-telegram-link.com"
                },
                {
                    "string": {
                        "en": "Another link",
                        "es": null,
                        "de": null,
                        "pl": null,
                        "ua": null,
                        "default": "Another link"
                    },
                    "url": "http://someurl.com"
                }
            ],
            "warehouse_country": {
                "code": "pl",
                "names": {
                    "en": "Poland",
                    "pl": "Polska",
                    "de": "Polski",
                    "es": "Polska",
                    "ua": null,
                    "default": "Poland"
                },
                "flag_url": "pl.svg"
            }
        }
    ]
}
```

### Standard `200` Response Breakdown

#### `count`

An `integer` representing the number of recipient objects returned in the `recipients` array.

#### `recipients`

An `array` of recipient objects. The size of the array matches the value of `count`.

#### `recipient` Object

Provides the details for a specific recipient, or individual/organisation that is soliciting for donations.

##### `recipient_id`

A `uuid`, the unique identifier for the specific recipient. This identifier should be stored by your implementation for additional API calls, such as when requesting the items that are required by a recipient.

##### `names`

An `object`, representing the translation of the recipient's name. May be an individual's name, or the name of an organisation. Provided are translations in all supported languages, with the key denoting the **language code** (i.e., `pl` for Polish), and the value representing the native translation/representation of the name in that language. All language codes are in lowercase.

> Some translations may not have been made available; in this instance, `null` is returned as the value for the given language code. In the example above, representations in `es`, `de`, `pl`, and `ua` are not supplied.

> A `default` language code is supplied, yielding a translation/representation to English. This is guaranteed to be present; it can be used as a fallback if the langauge being sought does not have a translation/representation available.

##### `tagline`

An `object`, representing a tagline for the recipient. This for example can provide a short motivation or description of what the recipient is seeking to motivate users to click on their name. Like with `names`, translations/representations are provided in all supported languages. The key denotes the **language code** (i.e., `es` for Spanish), and the value represents the native translation/representation of the tagline in that language. All language codes are in lowercase.

> Some representations may not be made available; in this instance, `null` is returned as the value for the given language code.

> Like with `names`, a `default` language code is supplied. This yields a translation/representation to English. This is guaranteed to be present; it can be used as a fallback if the language being sought does not have a translation/representation available.

##### `requires_password`

A `boolean` value, denoting whether the recipient's warehouse address should be publicly made available without requiring a password to reveal it.

**Assume for now that this is set to `false`.**

##### `contact_information`

An `array` of `contactDetail` objects. These provide a means for listing one or more ways to contact the recipient via some URL (e.g., through a Telegram URL, a Phone URL (`tel://`), or a E-Mail `mailto://` link). Each `contactDetail` object contains both `string` and `url` properties. `url` denotes the URL through which the recipient can be contacted. The `string` property is a further `object`, representing a human-friendly string representation to display to the user. `string` is provided in all supported languages, with the key denoting the **language code** (i.e., `ua` for Ukrainian). The value represents the native translation/representation of the tagline in that language. All language codes are in lowercase.

> Some `string` representations may not be made available in a given language; in this instance, `null` is returned as the value for the given language code.

> Like with `names` and `tagline`, a `default` language code is supplied for `string`. This yields a translation/representation to English. This is guaranteed to be present; it can be used as a fallback if the language being sought does not have a translation/representation available.

##### `warehouse_country`

A country `object`, which represents the country in which the recipient's warehouse is located. See the [country object reference](#country-object) for details on the properties provided here.

## <a id="recipient-address"></a>`/recipients/address/<uuid:recipient_id>/`

Returns an address for a given recipient's warehouse, specified by `recipient_id` in the URL.

> If a recipient's address is password protected, and either:
>
> * no password is supplied; or
> * an invalid password is supplied,
>
> the server will respond with a `403` error.

| **Property**          | **Value**                         |
|-----------------------|-----------------------------------|
| **Supported Methods** | `GET`                             |
| **Parameters**        | `recipient_id` (`uuid`)           |
| **Querystrings**      | `password` (`string`, *optional*) |
| **Return Codes**      | `200`, `403`, `404`, `500`        |

### Example Output

```json
{
    "recipient_id": "04a01001-3ae8-4669-a858-27097e8dae2a",
    "warehouse_address": {
        "country": {
            "code": "pl",
            "names": {
                "en": "Poland",
                "pl": "Polska",
                "de": "Polski",
                "es": "Polska",
                "ua": null,
                "default": "Poland"
            },
            "flag_url": "pl.svg"
        },
        "address": "Pl. Daszyńskiego Ignacego 138\r\nOpole\r\n45-059\r\nPoland"
    }
}
```

### Standard `200` Response Breakdown

#### `recipient_id`

A `uuid` representing the recipient's unique identifier.

#### `warehouse_address`

An `object`, consisting of both a `country` object and `address`. Details on the country object can be seen at the [previous definition of the object](#country-object). The `country` object represents the country in which the recipient's warehouse is located. The `address` is a string, representing the address to which items should be sent.

> The string representation of an `address` can be multiline - look for `\r\n` characters to denote the line break.

### Unauthorized `403` Error

This status is returned if the recipient has marked for their warehouse's delivery address to be password protected. The following body will be returned in this instance, along with the `403` code.

```json
{
    "message": "You do not have the rights to access this address.",
    "exception": "Unauthorized"
}
```

In order to fix this issue, provide the `password` querystring as part of the `GET` request. A plaintext password should be supplied. If the password is incorrect, the same `403` error will be returned.

### Unknown Recipient `404` Error

This status is returned if an unrecognised recipient `uuid` identifier is supplied, or if the identifier is valid but the recipient is inactive. The following body will be returned along with the `404` code.

```json
{
    "message": "The specificed recipient was not found.",
    "exception": "DoesNotExist"
}
```

### Server Error `500` Error

Other server errors can occur, such as database errors. These will be provided with the simple JSON response explaining what went wrong.

```json
{
    "message": "A key was not found.",
    "exception": "KeyError"
}
```

## <a id="items"></a>`/items/<uuid:recipient_id>/`

Returns all items that are currently available from the given recipient's (denoted by parameter `recipient_id`) list of items, as provided in their linked spreadsheet.

| **Property**          | **Value**               |
|-----------------------|-------------------------|
| **Supported Methods** | `GET`                   |
| **Parameters**        | `recipient_id` (`uuid`) |
| **Querystrings**      | N/A                     |
| **Return Codes**      | `200`, `404`, `500`     |

### Example Output

This example provides two items in the `items` array.

```json
{
    "items": [
        {
            "required": 1000,
            "ordered": null,
            "row_number": 0,
            "lowest_price": "27.50",
            "score": 1.5327272727,
            "is_high_priority": true,
            "item_name_by_language": {
                "en": "Tourniquet military CAT (or SOF-T less comfortable but still useful)",
                "default": "Tourniquet military CAT (or SOF-T less comfortable but still useful)",
                "es": "Torniquete de combate táctico médico CAT",
                "pl": "taktyczna opaska uciskowa  CAT",
                "de": null,
                "ua": null
            }
        },
        {
            "required": true,
            "ordered": null,
            "row_number": 2,
            "lowest_price": "2597.00",
            "score": 1.5003465537,
            "is_high_priority": true,
            "item_name_by_language": {
                "en": "Monocular Térmico Pulsar Helion 2 XQ50F",
                "default": "Monocular Térmico Pulsar Helion 2 XQ50F",
                "es": null,
                "pl": "Monokular termowizyjny",
                "de": null,
                "ua": null
            }
        }
    ],
    "recipient_id": "04a01001-3ae8-4669-a858-27097e8dae2a",
    "count": 2
}
```

### Standard `200` Response Breakdown

#### `recipient_id`

A `uuid` representing the unique identifier for the recipient. Mirrored from the request's parameters.

#### `count`

An `integer`, representing the total number of `item` objects in the `items` array.

#### `items`

An `array` of `item` objects, ordered in descending order by the `score` property of each. Each `item` object represents the details for a specific item that the recipient is seeking to acquire. Items shown have a least one valid link available for them (i.e., a link that is in stock and ships to the country where the recipient's warehouse is located).

#### `item` Object

Represents the details of a specific item that the recipient is soliciting for.

> **Note that available details vary from item to item; this is highly dependent upon the recipient keeping their spreadsheet and inventory of links up-to-date.**

> **Data is periodically refreshed from the data source; changes may not be immediately reflected.**

##### `required`

An `integer` representing the total quantity of items that are sought by the recipient.

> This value may not be provided by the recipient, in which case `null` will be returned.

##### `ordered`

An `integer` value representing the total number of items that have currently been ordered and delivered to the recipient before the last data refresh.

> The recipient may not provide this value, in which case `null` will be returned.

> Recipients often use the phrase `many` to denote that they do not have a specific target number in mind, but require plenty of the item. This is usually left to low value items. If this has been provied, a `boolean` value of `true` will be used in place instead.

##### `row_number`

An `integer` value denoting the row number in the recipient's source spreadsheet for the given item in question.

> **This is the closest we have to a unique identifier for a recipient's item, and should be treated as such.** Recipients have been instructed to not delete existing rows from their sheets to ensure integrity of this field.

##### `lowest_price`

A `string` value representing the lowest price from the associated valid links for the given items, shown in Euros.

> This value is already formatted to two decimal places, i.e., `"25.00"` for &euro;5.00.

##### `score`

A `float` representing the score for the item as assigned by the ranking algorithm. Items are ordered in descending order by this property.

##### `is_high_priority`

A `boolean` indiciating that the item is a sought-after item, or "high value". If indicated by the recipient as such, `true` is provided.

##### `item_name_by_language`

A further `object`, representing a human-friendly string representation to display to the user. `item_name_by_language` is provided in all supported languages, with the key denoting the **language code** (i.e., `en` for English). The value represents the native translation/representation of the item's name in that language. All language codes are in lowercase.

> Some `item_name_by_language` representations may not be made available in a given language; in this instance, `null` is returned as the value for the given language code.

> A `default` language code is supplied for `string`. This yields a translation/representation to English. This is guaranteed to be present; it can be used as a fallback if the language being sought does not have a translation/representation available.

### Unknown Recipient `404` Error

This status is returned if an unrecognised recipient `uuid` identifier is supplied, or if the identifier is valid but the recipient is inactive. The following body will be returned along with the `404` code.

```json
{
    "message": "The specificed recipient does not exist.",
    "exception": "DoesNotExist"
}
```

### Server Error `500` Error

A series of internal server errors can occur when attempting to connect to the Google Sheets API, or if the caching server is unavailable. These are all handled by a `500` error, with a body returned like the example below.

```json
{
    "message": "Connection failed.",
    "exception": "GoogleConnectionError"
}
```

Exceptions include:

* `CacheConnectionError`, if the server cannot connect to the cache server;
* `GoogleConnectionError`, if the server cannot connect to the Google API;
* `UnknownDocumentError`, if the document cannot be accessed;
* `UnknownSheetError`, if the document does not contain the expected sheet;
* `UnknownDataFrameError`, if an unrecognised `DataFrame` is accessed.

The `message` property will provide an English representation of the specified error. Other exceptions are possible if database errors occur, for example.

## <a id="links"></a>`/links/<uuid:recipient_id>/<int:row_number>/`

Provides all vetted, available links for a given item.

| **Property**          | **Value**                                         |
|-----------------------|---------------------------------------------------|
| **Supported Methods** | `GET`                                             |
| **Parameters**        | `recipient_id` (`uuid`), `row_number` (`integer`) |
| **Querystrings**      | N/A                                               |
| **Return Codes**      | `200`, `404`, `500`                               |

### Example Output

This example provides a single link for a given item (denoted by the `recipient_id` and `row_number` properties).

```json
{
    "links": [
        {
            "url": "https://www.a-alvarez.com/caza/monoculares_termicos/100038699/monocular-termico-pulsar-helion-2-xq50f",
            "domain": "a-alvarez.com",
            "price": "2597.00",
            "last_checked": "2022-03-30T00:00:00Z",
            "in_stock": true,
            "ships_to": [
                {
                    "code": "pl",
                    "names": {
                        "en": "Poland",
                        "pl": "Polska",
                        "de": "Polski",
                        "es": "Polska",
                        "ua": null,
                        "default": "Poland"
                    },
                    "flag_url": "pl.svg"
                }
            ]
        }
    ],
    "recipient_id": "04a01001-3ae8-4669-a858-27097e8dae2a",
    "row_number": 2,
    "count": 1
}
```

### Standard `200` Response Breakdown

#### `recipient_id`

A `uuid` representing the unique identifier for the recipient. Mirrored from the request's parameters.

#### `row_number`

An `integer` representing the row number of the selected item in the recipient's source spreadsheet.

#### `count`

An `integer` denoting the total number of `link` items in the `links` array.

#### `links`

An `array` of `link` objects. Provides the links available for use by the user.

> **Note that not all saved links will be shown.** At present, links are hidden if:
>
> * the item is marked as out of stock at the link; or
> * the shop linked to does not ship to the country where the recipient's warehouse is located.

Each `link` object is comprised of the following properties.

##### `url`

A `string` representing the full URL to access the item at the specified online shop. This URL is escaped and ready to be placed into an anchor.

##### `domain`

A `string` of the link's domain. For example, a URL of `https://www.amazon.de` will yield `amazon.de` here. This is for presentational purposes.

##### `price`

Provides the latest checked price, in Euros, of the item on the website given. Formatted as a `string`, to two decimal places. For example, a value of `"129.99"` represents &euro;129.99.

##### `last_checked`

A `string`, representing a timezone-aware ISO-8601 formatted date/time representation. This denotes the last date/time where the price was updated. For presentational purposes.

##### `in_stock`

A `boolean` that denotes whether the item is marked in stock (`true`) or not.

##### `ships_to`

An `array` of `country` objects. Each `country` listed in this array denotes that the shop hosting the link shops the given item to the country in question. [Refer to earlier documentation on the `country` object for the properties provided](#country-object).

### Unknown Recipient `404` Error

This status is returned if an unrecognised recipient `uuid` identifier is supplied, or if the identifier is valid but the recipient is inactive. The following body will be returned along with the `404` code.

```json
{
    "message": "The specificed recipient does not exist.",
    "exception": "DoesNotExist"
}
```

### Server Error `500` Error

A series of internal server errors can occur when attempting to connect to the Google Sheets API, or if the caching server is unavailable. These are all handled by a `500` error, with a body returned like the example below.

```json
{
    "message": "Connection failed.",
    "exception": "GoogleConnectionError"
}
```

Exceptions include:

* `CacheConnectionError`, if the server cannot connect to the cache server;
* `GoogleConnectionError`, if the server cannot connect to the Google API;
* `UnknownDocumentError`, if the document cannot be accessed;
* `UnknownSheetError`, if the document does not contain the expected sheet;
* `UnknownDataFrameError`, if an unrecognised `DataFrame` is accessed.

The `message` property will provide an English representation of the specified error. Other exceptions are possible if database errors occur, for example.

## <a id="save"></a>`/save/`

Provides the ability to save a complete request to the server.

| **Property**          | **Value**                  |
|-----------------------|----------------------------|
| **Supported Methods** | `POST`                     |
| **Parameters**        | N/A                        |
| **Querystrings**      | N/A                        |
| **Return Codes**      | `201`, `400`, `404`, `500` |

In this example, we provide both request and response examples.

## Request Body

The following complete example is a valid request. This is submitted as the body of the `POST` request.

```json
{
    "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_6) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/99.0.4844.51 Safari/537.36",
    "recipient_id": "04a01001-3ae8-4669-a858-27097e8dae2a",
    "selected": [
        {
            "store_domain": "shop.pl",
            "screenshots": [
                "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8/5+hHgAHggJ/PchI7wAAAABJRU5ErkJggg=="
            ],
            "selected_items": [
                {
                    "url": "https://www.a-alvarez.com/caza/monoculares_termicos/100038699/monocular-termico-pulsar-helion-2-xq50f",
                    "name": "Name of Item",
                    "quantity": 2,
                    "row_number": 0
                }
            ]
        }
    ]
}
```

## Request Body Breakdown

Below are descriptions for each of the properties of the JSON object that must be sent to the server when calling `/save/`. **Note that all properties are required.**

### `user_agent`

A `string` object that allows the inclusion of the user's web browser user agent string.

### `recipient_id`

A `uuid` that identifies the recipient for which the request is being saved for.

### `selected`

An `array` of `selection` objects.

### `selection` Object

A `selection` object represents the summary of a transaction that takes place within a particular web-based store. Think of this as the *receipt* that you will receive. Each `selection` object consists of a number of properties.

#### `store_domain`

A `string` representing the domain from which the item was purchased from. For example, if the item was purchased from `https://www.amazon.de/`, the `store_domain` will be `amazon.de`.

> A complete URL can be provided; in this scenario, the server is able to process the URL and extract the domain and TLD.

#### `screenshots`

An `array` of `string`s, with each string yielding a base64 representation of a screenshot (`.png`, `.jpg`, etc.). These screenshots should be pages confirming orders from users on the respective website.

#### `selected_items`

An `array` of `selectedItem` objects. This array provides data on what item have been selected by the user, from the store in question. Each `selectedItem` possesses a number of additional properties.

##### `url`

This `string` represents the full URL of the item on its online shop. This **must** match a known URL already present in the database. If not, a `404` error will result.

##### `name`

A `string` denoting the name of the item, **in English (default)**.

##### `quantity`

An `integer` representing the quantity of the item selected by the user. Must be greater than zero.

##### `row_number`

A further `integer`, this time representing the row number from the spreadsheet associated with the recipient, which allows us to map the selected URL to an item.

## Example Output

If successful, the server will respond with a `201` status code, and a body with output similar to the example below.

```json
{
    "recipient_id":"04a01001-3ae8-4669-a858-27097e8dae2a",
    "user_request_id":"4368c03f-db5f-4e41-9ee3-28ca08542c18"
}
```

### Standard `201` Response Breakdown

### `recipient_id`

Denotes the `uuid` for the recipient who has requested the items in the first place.

### `user_request_id`

Denotes the `uuid` of the new user request object that was created when everything sent to the server was saved. This can be displayed to the user (if you want) to let them take a note of the identifier, if they wish.

### Bad Request `400` Error

A `400` error code is returned if the JSON body is malformed, or missing information. The server will respond with a small JSON response, with the `message` property providing details on what is causing the problem.

```json
{
    "message": "Expecting value: line 17 column 17 (char 769)",
    "exception": "ImproperlyFormattedBodyError"
}
```

Exceptions possible with a `400` error code include the following.

* `ImproperlyFormattedBodyError` - the JSON body was malformed.
* `ValidationFailureError` - the JSON body failed validation checks.

### Unknown Details `404` Error

If an unknown recipient `uuid` or link/URL are provided, a `404` error will be returned. Like above, a small JSON response will be provided with details.

```json
{
    "message": "A link was not recognised.",
    "exception": "DoesNotExist"
}
```

Exceptions possible with a `404` include the following.

* `DoesNotExist` - an unknown recipient `uuid` was supplied.
* `DoesNotExist` - an unknown link/URL was supplied.

### Server Error `500` Error

Other server errors can occur, such as database errors. These will also be provided with the simple JSON response explaining what went wrong.

```json
{
    "message": "A key was not found.",
    "exception": "KeyError"
}
```
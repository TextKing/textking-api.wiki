* GET /languages/source
Request: =GET GET /languages/source=

Returns a collection of all source languages supported by TEXTKING.

** Query parameters
|Parameter|Description|
|-+-|
|per_page|An integer value defining how many entries should be returned. Only values between 1 and 100 (both inclusive) are allowed. If not given, this defaults to 100.|
|page|Return search results starting at a given page. Used for paging through more than one page of results.|

** Request headers
|Header|Description|
|-+-|
|Authorize|[[Authorization and authentication][oAuth 2 authentication header]]|
|Accept| =application/json= or =application/xml= |

** Response status codes
|HTTP status|Description|
|-+-|
|200 Ok|Successful request.|

** Example
Load the complete list if source languages:
#+BEGIN_EXAMPLE
GET /v1/languages/source HTTP/1.1
Host: api.textking.com
Accept: application/json
Authorize: Bearer youraccesstoken
#+END_EXAMPLE

Response:
#+BEGIN_EXAMPLE
HTTP/1.1 200 Ok
Content-Type: application/json; charset=utf-8

{
    "page": 1,
    "per_page": 100,
    "total": 59,
    "items": [
        {
            "code": "afr",
            "name": "Afrikaans",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/afr"
                }
            ]
        },
        {
            "code": "sqi",
            "name": "Albanisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/sqi"
                }
            ]
        },
        {
            "code": "ara",
            "name": "Arabisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/ara"
                }
            ]
        },
        {
            "code": "aze",
            "name": "Azeri",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/aze"
                }
            ]
        },
        {
            "code": "eus",
            "name": "Baskische",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/eus"
                }
            ]
        },
        {
            "code": "bul",
            "name": "Bulgarisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/bul"
                }
            ]
        },
        {
            "code": "zho",
            "name": "Chinesisch (traditionell)",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/zho"
                }
            ]
        },
        {
            "code": "zho",
            "name": "Chinesisch (vereinfacht)",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/zho"
                }
            ]
        },
        {
            "code": "dan",
            "name": "Dänisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/dan"
                }
            ]
        },
        {
            "code": "deu",
            "name": "Deutsch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/deu"
                }
            ]
        },
        {
            "code": "eng",
            "name": "Englisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/eng"
                }
            ]
        },
        {
            "code": "est",
            "name": "Estnisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/est"
                }
            ]
        },
        {
            "code": "fin",
            "name": "Finnisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/fin"
                }
            ]
        },
        {
            "code": "fra",
            "name": "Französisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/fra"
                }
            ]
        },
        {
            "code": "glg",
            "name": "Galizisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/glg"
                }
            ]
        },
        {
            "code": "ell",
            "name": "Griechisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/ell"
                }
            ]
        },
        {
            "code": "heb",
            "name": "Hebräisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/heb"
                }
            ]
        },
        {
            "code": "hin",
            "name": "Hindi",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/hin"
                }
            ]
        },
        {
            "code": "ind",
            "name": "Indonesisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/ind"
                }
            ]
        },
        {
            "code": "gle",
            "name": "Irish",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/gle"
                }
            ]
        },
        {
            "code": "isl",
            "name": "Isländisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/isl"
                }
            ]
        },
        {
            "code": "ita",
            "name": "Italienisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/ita"
                }
            ]
        },
        {
            "code": "jpn",
            "name": "Japanisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/jpn"
                }
            ]
        },
        {
            "code": "kaz",
            "name": "Kasachisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/kaz"
                }
            ]
        },
        {
            "code": "cat",
            "name": "Katalanisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/cat"
                }
            ]
        },
        {
            "code": "kor",
            "name": "Koreanisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/kor"
                }
            ]
        },
        {
            "code": "hrv",
            "name": "Kroatisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/hrv"
                }
            ]
        },
        {
            "code": "lat",
            "name": "Latein",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/lat"
                }
            ]
        },
        {
            "code": "lav",
            "name": "Lettisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/lav"
                }
            ]
        },
        {
            "code": "lit",
            "name": "Litauisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/lit"
                }
            ]
        },
        {
            "code": "ltz",
            "name": "Luxemburgisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/ltz"
                }
            ]
        },
        {
            "code": "mkd",
            "name": "Makedonisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/mkd"
                }
            ]
        },
        {
            "code": "msa",
            "name": "Malaiisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/msa"
                }
            ]
        },
        {
            "code": "mlt",
            "name": "Malteser",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/mlt"
                }
            ]
        },
        {
            "code": "mar",
            "name": "Marathi",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/mar"
                }
            ]
        },
        {
            "code": "nep",
            "name": "Nepali",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/nep"
                }
            ]
        },
        {
            "code": "nld",
            "name": "Niederländisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/nld"
                }
            ]
        },
        {
            "code": "nob",
            "name": "Norwegisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/nob"
                }
            ]
        },
        {
            "code": "fas",
            "name": "Persisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/fas"
                }
            ]
        },
        {
            "code": "pol",
            "name": "Polnisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/pol"
                }
            ]
        },
        {
            "code": "por",
            "name": "Portugiesisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/por"
                }
            ]
        },
        {
            "code": "ron",
            "name": "Rumänisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/ron"
                }
            ]
        },
        {
            "code": "rus",
            "name": "Russisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/rus"
                }
            ]
        },
        {
            "code": "san",
            "name": "Sanskrit",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/san"
                }
            ]
        },
        {
            "code": "gla",
            "name": "Schottisch-Gälisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/gla"
                }
            ]
        },
        {
            "code": "swe",
            "name": "Schwedisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/swe"
                }
            ]
        },
        {
            "code": "srp",
            "name": "Serbisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/srp"
                }
            ]
        },
        {
            "code": "nso",
            "name": "Sesotho sa Leboa",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/nso"
                }
            ]
        },
        {
            "code": "slk",
            "name": "Slowakisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/slk"
                }
            ]
        },
        {
            "code": "slv",
            "name": "Slowenisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/slv"
                }
            ]
        },
        {
            "code": "spa",
            "name": "Spanisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/spa"
                }
            ]
        },
        {
            "code": "ces",
            "name": "Tschechisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/ces"
                }
            ]
        },
        {
            "code": "tur",
            "name": "Türkisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/tur"
                }
            ]
        },
        {
            "code": "ukr",
            "name": "Ukrainisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/ukr"
                }
            ]
        },
        {
            "code": "hun",
            "name": "Ungarisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/hun"
                }
            ]
        },
        {
            "code": "urd",
            "name": "Urdu",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/urd"
                }
            ]
        },
        {
            "code": "vie",
            "name": "Vietnamesisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/vie"
                }
            ]
        },
        {
            "code": "cym",
            "name": "Walisisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/cym"
                }
            ]
        },
        {
            "code": "bel",
            "name": "Weißrussisch",
            "localization_language": "deu",
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.dev/v1/language/bel"
                }
            ]
        }
    ],
    "links": [
        {
            "rel": "self",
            "href": "https://api.textking.dev/v1/languages/source?page=1&per_page=100"
        }
    ]
}
#+END_EXAMPLE
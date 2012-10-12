* GET /language/{languageCode}
Request: =GET /language/{languageCode}=

Returns a single language with the given language code.

** Request headers
|Header|Description|
|-+-|
|Authorize|[[Authorization and authentication][oAuth 2 authentication header]]|
|Accept| =application/json= or =application/xml= |

** Response status codes
|HTTP status|Description|
|-+-|
|200 Ok|Successful request.|
|400 Bad Request|The language code is not a valid [[http://www.loc.gov/standards/iso639-2/php/code_list.php][ISO 639-2/T]] language code.|
|404 Not Found|The language with the given language code does not exist.|

** Example
Load the project with the ID =9f7f369f-670b-4bc0-8925-0344bfb68b70=:
#+BEGIN_EXAMPLE
GET /v1/project/9f7f369f-670b-4bc0-8925-0344bfb68b70 HTTP/1.1
Host: api.textking.com
Accept: application/json
Authorize: Bearer youraccesstoken
#+END_EXAMPLE

Response:
#+BEGIN_EXAMPLE
HTTP/1.1 200 Ok
Content-Type: application/json; charset=utf-8

{
    "id": "9f7f369f-670b-4bc0-8925-0344bfb68b70",
    "number": "EN1216954",
    "name": "My Translation Project",
    "due_date": "2012-10-22T00:00:00",
    "state": "running",
    "currency": "EUR",
    "net_price": 19.4,
    "vat": 8,
    "coupon_name": null,
    "coupon_value": null,
    "discount_customer": 0,
    "discount_project": 0,
    "affiliate_id": null,
    "billing_address": "9c6f23b6-167d-4b01-977f-4de799e3abf3",
    "links": [
        {
            "rel": "self",
            "href": "https://api.textking.com/v1/project/9f7f369f-670b-4bc0-8925-0344bfb68b70"
        },
        {
            "rel": "urn:textking:jobs",
            "href": "https://api.textking.com/v1/project/9f7f369f-670b-4bc0-8925-0344bfb68b70/jobs"
        },
        {
            "rel": "urn:textking:line_items",
            "href": "https://api.textking.com/v1/project/9f7f369f-670b-4bc0-8925-0344bfb68b70/line-items"
        },
        {
            "rel": "urn:textking:billing_address",
            "href": "https://api.textking.com/v1/account/address/9c6f23b6-167d-4b01-977f-4de799e3abf3"
        }
    ]
}
#+END_EXAMPLE
* GET /project/{projectId}/jobs
Request: =GET /project/{projectId}/jobs=

Returns a collection of jobs for a project.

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
|400 Bad Request|The project ID was not a valid [[http://tools.ietf.org/html/rfc4122][UUID]].|
|404 Not Found|The project with the given ID does not exist.|

** Example
Load the jobs for the project with the ID =74114f98-49fd-488c-a244-701d2683bc6d=:
#+BEGIN_EXAMPLE
GET /v1/project/74114f98-49fd-488c-a244-701d2683bc6d/jobs HTTP/1.1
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
    "total": 1,
    "items": [
        {
            "id": "a1f3b955-1bda-462e-91e7-22e8981333cc",
            "number": "EN1216954-01",
            "name": "Alice-de.docx",
            "source_language": "ara",
            "target_language": "zho",
            "quality": "translation-and-correction",
            "topic": "8576549a-097f-45b3-8c59-fb3d6a03147d",
            "briefing": null,
            "state": "translation-pending",
            "words": 2101,
            "net_price": 455.92,
            "currency": "EUR",
            "translations": null,
            "links": [
                {
                    "rel": "self",
                    "href": "https://api.textking.com/v1/project/74114f98-49fd-488c-a244-701d2683bc6d/job/a1f3b955-1bda-462e-91e7-22e8981333cc"
                },
                {
                    "rel": "urn:textking:project",
                    "href": "https://api.textking.com/v1/project/74114f98-49fd-488c-a244-701d2683bc6d"
                },
                {
                    "rel": "urn:textking:document",
                    "href": "https://api.textking.com/v1/project/74114f98-49fd-488c-a244-701d2683bc6d/job/a1f3b955-1bda-462e-91e7-22e8981333cc/document"
                },
                {
                    "rel": "urn:textking:topic",
                    "href": "https://api.textking.com/v1/topic/8576549a-097f-45b3-8c59-fb3d6a03147d"
                }
            ]
        }
    ],
    "links": [
        {
            "rel": "self",
            "href": "https://api.textking.com/v1/project/74114f98-49fd-488c-a244-701d2683bc6d/jobs?page=1&per_page=100"
        }
    ]
}
#+END_EXAMPLE
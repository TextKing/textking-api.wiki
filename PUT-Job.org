* PUT /project/{projectId}/job/{jobId}
Request: =PUT /project/{projectId}/job/{jobId}=

Updates an existing job with the given ID. You can only modify jobs if the job's project has the state =prepared=.

When updating a job you can set the following attributes:

 - =name=: The job name (required, can be any non-empty string).
 - =source_language=: The [[http://www.loc.gov/standards/iso639-2/php/code_list.php][ISO 639-2/T]] language code of the source language (required).
 - =target_language=: The [[http://www.loc.gov/standards/iso639-2/php/code_list.php][ISO 639-2/T]] language code of the target language (required).
 - =quality=: The type of translation, can be either =translation= or =translation-and-correction" (required).
 - =topic=: Any topic ID
 - =briefing=: A string containing further briefing information for the job.
 - =is_active=: A boolean flag indicating whether this job is active or not. Inactive jobs will be ignored when the project is started and will not get translated. Default =true=.

** Request headers
|Header|Description|
|-+-|
|Authorize|[[Authorization and authentication][oAuth 2 authentication header]]|
|Accept| =application/json= or =application/xml= |
|Content-Type| The content type of the posted data (=application/json= or =application/xml=)|

** Response status codes
|HTTP status|Description|
|-+-|
|201 Created|The project was successfully updated, the =Content-Location= header contains the URI of the updated project.|
|400 Bad Request|The input data was incomplete or contained errors.|
|403 Forbidden|You are not allowed to update the project, e.g. when the project's state is not =prepared=.|
|404 Not Found|The project with the given ID does not exist.|

** Example
Set a new topic and briefing for the job with the ID =be2bdb76-afe4-4291-bb33-5f3e4019a05e=:

#+BEGIN_EXAMPLE
PUT /v1/bc141454-5949-401b-9c05-7591ee2f5624/job/be2bdb76-afe4-4291-bb33-5f3e4019a05e HTTP/1.1
Host: api.textking.com
Accept: application/json
Content-Type: application/json
Authorize: Bearer youraccesstoken

{
    "topic": "49353ab0-fdbf-4e1c-a063-cdf4aad98782",
    "briefing": "Some remarks for the translator"
}
#+END_EXAMPLE

Response:
#+BEGIN_EXAMPLE
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8
Location: https://api.textking.com/v1/project/bc141454-5949-401b-9c05-7591ee2f5624/job/3bfaa57a-7385-4fec-ae1a-ba2c6bea5679
Content-Location: https://api.textking.com/v1/project/bc141454-5949-401b-9c05-7591ee2f5624/job/3bfaa57a-7385-4fec-ae1a-ba2c6bea5679

{
    "id": "3bfaa57a-7385-4fec-ae1a-ba2c6bea5679",
    "number": null,
    "name": "My new translation job DE -> EN",
    "source_language": "deu",
    "target_language": "eng",
    "quality": "translation",
    "topic": "49353ab0-fdbf-4e1c-a063-cdf4aad98782",
    "briefing": "Some remarks for the translator",
    "state": "new",
    "words": null,
    "net_price": null,
    "currency": null,
    "is_active": true,
    "links": [
        {
            "rel": "self",
            "href": "https://api.textking.com/v1/project/bc141454-5949-401b-9c05-7591ee2f5624/job/3bfaa57a-7385-4fec-ae1a-ba2c6bea5679"
        },
        {
            "rel": "urn:textking:project",
            "href": "https://api.textking.com/v1/project/bc141454-5949-401b-9c05-7591ee2f5624"
        },
        {
            "rel": "urn:textking:topic",
            "href": "https://api.textking.com/v1/topic/49353ab0-fdbf-4e1c-a063-cdf4aad98782"
        }
    ]
}
#+END_EXAMPLE
* DELETE /project/{projectId}/job/{jobId}
Request: =DELETE /project/{projectId}/job/{jobId}=

Deletes an existing job with the given ID. Jobs can obly be deleted, when the corresponding project’s state is =prepared=.

** Request headers
|Header|Description|
|-+-|
|Authorize|[[Authorization and authentication][oAuth 2 authentication header]]|

** Response status codes
|HTTP status|Description|
|-+-|
|204 Not Content|The job was successfully deleted. The response does not contain a body.|
|400 Bad Request|Either the job ID or the project ID is not a valid [[http://tools.ietf.org/html/rfc4122][UUID]].|
|403 Forbidden|You are not allowed to delete the job, e.g. when the corresponding project’s state is not =prepared=.|
|404 Not Found|The job or project with the given ID does not exist.|

** Example
Delete the job with the ID =be2bdb76-afe4-4291-bb33-5f3e4019a05e=:

#+BEGIN_EXAMPLE
DELETE /v1/project/bc141454-5949-401b-9c05-7591ee2f5624/job/be2bdb76-afe4-4291-bb33-5f3e4019a05e HTTP/1.1
Host: api.textking.com
Authorize: Bearer youraccesstoken
#+END_EXAMPLE

Response:
#+BEGIN_EXAMPLE
HTTP/1.1 204 No Content
#+END_EXAMPLE
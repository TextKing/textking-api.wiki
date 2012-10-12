* DELETE /project/{projectId}
Request: =DELETE /project/{projectId}=

Deletes an existing project with the given ID. Only projects in the state prepared can be deleted.

** Request headers
|Header|Description|
|-+-|
|Authorize|[[Authorization and authentication][oAuth 2 authentication header]]|

** Response status codes
|HTTP status|Description|
|-+-|
|204 Not Content|The project was successfully deleted. The response does not contain a body.|
|403 Forbidden|You are not allowed to delete the project, e.g. when the project's state is not =prepared=.|
|404 Not Found|The project with the given ID does not exist.|

** Example
Delete the project with the ID =29163f4f-7c8f-4baf-adf3-753c1df429c2=:

#+BEGIN_EXAMPLE
DELETE /v1/project/29163f4f-7c8f-4baf-adf3-753c1df429c2 HTTP/1.1
Host: api.textking.com
Authorize: Bearer youraccesstoken
#+END_EXAMPLE

Response:
#+BEGIN_EXAMPLE
Status code: 204 No Content
#+END_EXAMPLE
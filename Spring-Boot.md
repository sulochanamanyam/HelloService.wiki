# Webservices
  * Soap
  * REST
# REST API:
**_REST_**: Representational State Transfer
**_API_**:  Application programming interface

**Request is made up of four things:**
* The endpoint
   1. The endpoint (or route) is the url you request for
   2. Path determines the resource you’re requesting for
* The method - Create, Read, Update and Delete
  1. GET
  2. POST
  3. PUT
  4. DELETE

* The headers
* The data (or body)

### Authentication
* With a username and password (also called basic authentication)
* With a secret token (oAuth)
## HTTP Status Codes And Error Messages
* 200, OK − shows success.
* 201, CREATED − when a resource is successfully created using POST or PUT request. Returns link to the newly created resource using the location header.
* 204, NO CONTENT − when response body is empty. For example, a DELETE request.
* 304, NOT MODIFIED − used to reduce network bandwidth usage in case of conditional GET requests. Response body should be empty. Headers should have date, location, etc.
* 400, BAD REQUEST − states that an invalid input is provided. For example, validation error, missing data.
* 401, UNAUTHORIZED − states that user is using invalid or wrong authentication token.
* 403, FORBIDDEN − states that the user is not having access to the method being used. For example, Delete access without admin rights.
* 404, NOT FOUND − states that the method is not available.
* 500, INTERNAL SERVER ERROR − states that the server has thrown some exception while executing the method.

 1. Informational responses (100–199)
1.  Successful responses (200–299)
1.  Redirects (300–399)
1.  Client errors (400–499)
1.  Server errors (500–599)

## Spring Profiles: 
* Spring Profiles  segregate application configuration based on environments
# Spring Boot
Spring Boot is an open source Java-based framework used to create a micro Service. It is developed by Pivotal Team and is used to build stand-alone and production ready spring applications.  
  ## features
Create stand-alone Spring applications

Embed Tomcat, Jetty or Undertow directly (no need to deploy WAR files)

Provide opinionated 'starter' dependencies to simplify your build configuration

Automatically configure Spring and 3rd party libraries whenever possible

Provide production-ready features such as metrics, health checks, and externalized configuration

Absolutely no code generation and no requirement for XML configuration
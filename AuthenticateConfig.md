1. <a href="#overview">Overview</a>
1. <a href="#declaration">Declaring an AuthenticateConfig</a>
1. <a href="#parameters">API Parameters</a>

<a name="overview" />
## Overview

`AuthenticateConfig` creates an endpoint that is intended to be used for testing Basic Http Authentication.

* creates an authentication page that validates Basic Http Authentication credentials.
* creates an authorization page that validates authorization to an endpoint.
* responds with one of the IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).
* supports the http verbs: `GET`, `POST`, `PUT`, `DELETE`.

The demo project [action-figure-magic](https://github.com/damianmcdonald/action-figure-magic) makes use of an `AuthenticateConfig` mock, an example of which can be seen [at this endpoint](TODO_HEROKU_APP_LINK). 

<a name="declaration" />
## Declaring an AuthenticateConfig
	
[com.github.damianmcdonald.restmagic.configurators.AuthenticateConfig](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/AuthenticateConfig.scala)

```scala
import com.github.damianmcdonald.restmagic.configurators._
import com.github.damianmcdonald.restmagic.system.RegistrableMock
import spray.http.HttpMethods._
import spray.http.MediaTypes._
import spray.routing.Directives._

class MyMockApi extends RegistrableMock {

  private val authenticateApi = AuthenticateConfig(
    httpMethod = POST,
    securePathPrefix = "restmagic" / "logon",
    authenticatePath = "authenticate",
    authorizePath = "authorize",
    credentials = Map(
                      "luke" -> "12345", 
                      "han" -> "qwerty", 
                      "yoda" -> "654321"
                  ),
    authorizedUsers = List("luke", "yoda"),
    produces = `application/json`,
    authenticateResponseData = """{ "status": "authenticated" }""",
    authorizeResponseData = """{ "status": "authorized" }""",
    displayName = "Authenticate example",
    displayUrl = "/restmagic/logon"
  )

  def getApiConfig: List[RootApiConfig] = {
    List(
      authenticateApi
    )
  }

}
```

This example will create a RESTful web service that:

* creates two endpoints at
  *  [http://locahost:8085/restmagic/logon/authenticate](http://locahost:8085/restmagic/logon/authenticate)
  *  [http://locahost:8085/restmagic/logon/authorize](http://locahost:8085/restmagic/logon/authorize)
* accepts http verb `POST` requests
* produces a response of the MIME type `application/json`
* responds with
  * { "status": "authenticated" } for successful authentication
  * { "status": "authorized" } for successful authorization
  * Http error code: 401 for authorization failures
  * Http error code: 403 for authorization failures

<a name="parameters" />
## API Parameters

### httpMethod

`httpMethod` is a required parameter of type [spray.http.HttpMethod](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.HttpMethods$). 

Supported HttpMethods are `GET`, `POST`, `PUT`, `DELETE`.

Example:
```scala
httpMethod = GET
```

### securePathPrefix

`securePathPrefix` is a required parameter of type [spray.routing.PathMatcher0](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.routing.PathMatcher).

Spray provides a powerful [Path Matching DSL](http://spray.io/documentation/1.2.2/spray-routing/path-directives/pathmatcher-dsl/). RestMagic uses this DSL to define the endpoints that will service requests.

In the case of `AuthenticateConfig`, the `securePathPrefix` is composed of *String* elements separated by the special */* character.

Please note that it is not required to use a leading */* character.

The test classes contained in [src/test/scala/com/github/damianmcdonald/restmagic/testapi](https://github.com/damianmcdonald/rest-magic/tree/master/src/test/scala/com/github/damianmcdonald/restmagic/testapi) containing many examples defining endpoints using [spray.routing.PathMatcher0].

Example:
```scala
securePathPrefix = "restmagic" / "logon"
```

### authenticatePath

See `securePathPrefix`.

`authenticatePath` defines the endpoint that will be accessed to validate basic http credentials.

The supplied credentials will be validated against the `credentials` Map.

An authentication failure will result in a Http error code: 401.

The path is appended to the path already defined by `securePathPrefix`.

Example:
```scala
securePathPrefix = "restmagic" / "logon"
authenticatePath = "authenticate"
// the authentication end point would become; restmagic/logon/authenticate
```

### authorizePath

See `securePathPrefix`.

`authorizePath` defines the endpoint that will be used to test authorization.

The supplied credentials will be validated against the `authorizedUsers` List to determine if the user is authorized to access the resource.

An authentication failure will result in a Http error code: 403.

The path is appended to the path already defined by `securePathPrefix`.

Example:
```scala
securePathPrefix = "restmagic" / "logon"
authenticatePath = "authorize"
// the authorization end point would become; restmagic/logon/authorize
```

### credentials

`credentials` is a required parameter of type [Map[String, String]].

It takes the format `(username -> password)`.

The `credentials` map is used to validate the provided Http Basic Authentication credentials.

Example:
```scala
credentials = Map(
                  "luke" -> "12345", 
                  "han" -> "qwerty", 
                  "yoda" -> "654321"
              )
```

### authorizedUsers

`authorizedUsers` is a required parameter of type [List[String]].

It contains the names of the users (from the `credentials` map) that are authorized to access the endpoint defined by `authorizePath`.

Example:
```scala
authorizedUsers = List("luke", "yoda")
```

### produces

`produces` is a required parameter of type [spray.http.MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

RestMagic supports the IANA MIME media types as defined in [spray.http.MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

The data that your mock service responds with, as defined by parameter `responseData`, should match the type defined via `produces`. 

Example:
```scala
produces = `application/json`
```

### authenticateResponseData

`authenticateResponseData` is a required parameter of type `String`. 

It represents the literal response that will be returned following successful authentication.

An authentication failure will result in a Http error code: 401.

Example:
```scala
authenticateResponseData = """{ "status": "authenticated" }"""
```

### authorizeResponseData

`authorizeResponseData` is a required parameter of type `String`.

It represents the literal response that will be returned following successful authorization.

An authorization failure will result in a Http error code: 403.

Example:
```scala
authorizeResponseData = """{ "status": "authorized" }"""
```

### displayName

`displayName` is an optional parameter of type `String`.

RestMagic contains a registry detailing every mock service.

The registry can be accessed at: 

[http://localhost:8085/restmagic/registry/registry.html](http://localhost:8085/restmagic/registry/registry.html)

The `displayName` defines the name that will be shown in the RestMagic registry for this mock.

Example:
```scala
displayName = "My Rest Api"
```

### displayUrl

`displayUrl` is an optional parameter of type `String`.

RestMagic contains a registry detailing every mock service.

The registry can be accessed at: 

[http://localhost:8085/restmagic/registry/registry.html](http://localhost:8085/restmagic/registry/registry.html)

The `displayUrl` defines the firendly url that will be shown in the RestMagic registry for this mock.

Example:
```scala
displayUrl = "/restmagic/logon"
```






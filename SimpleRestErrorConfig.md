1. <a href="#overview">Overview</a>
1. <a href="#declaration">Declaring a SimpleRestErrorConfig</a>
1. <a href="#parameters">API Parameters</a>

<a name="overview" />
## Overview

`SimpleRestErrorConfig` creates an endpoint that does not support parameters and responds with one of the Http Status Codes as defined in [StatusCodes](http://spray.io/documentation/1.1-SNAPSHOT/api/index.html#spray.http.StatusCodes$).

`SimpleRestErrorConfig` supports the http verbs: `GET`, `POST`, `PUT`, `DELETE`.

<a name="declaration" />
## Declaring a SimpleRestErrorConfig
	
[com.github.damianmcdonald.restmagic.configurators.SimpleRestErrorConfig](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/SimpleRestErrorConfig.scala)

```scala
import com.github.damianmcdonald.restmagic.configurators._
import com.github.damianmcdonald.restmagic.configurators.DataMode._
import com.github.damianmcdonald.restmagic.configurators.ServeMode._
import com.github.damianmcdonald.restmagic.configurators.SimpleRestConfig
import com.github.damianmcdonald.restmagic.system.RegistrableMock
import spray.http.MediaTypes._
import spray.routing.Directives._
import spray.http.StatusCodes._
import spray.http.HttpMethods._

class MyMockApi extends RegistrableMock {

  private val simpleRestErrorApi = SimpleRestErrorConfig(
    httpMethod = GET,
    apiPath = "restmagic" / "simplerest" / "error",
    errorCode = InternalServerError,
    errorMessage = "Example of 500 Internal Server Error from RestMagic",
    displayName = "Simple Rest Error example",
    displayUrl = "restmagic/simplerest/error"
  )

  def getApiConfig: List[RootApiConfig] = {
    List(
      simpleRestErrorApi
    )
  }

}
```

This example will create a RESTful web service that:

* creates an endpoint at 

  [http://locahost:8085/restmagic/simplerest/error](http://locahost:8085/restmagic/simplerest/error)
* accepts http verb `GET` requests
* produces a Http error with a status code of 500
* responds with the error message text; Example of 500 Internal Server Error from RestMagic

<a name="parameters" />
## API Parameters

### httpMethod

`httpMethod` is a required parameter of type [spray.http.HttpMethod](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.HttpMethods$). 

Supported HttpMethods are `GET`, `POST`, `PUT`, `DELETE`.

Example:
```scala
httpMethod = GET
```

### apiPath

`apiPath` is a required parameter of type [spray.routing.PathMatcher0](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.routing.PathMatcher).

Spray provides a powerful [Path Matching DSL](http://spray.io/documentation/1.2.2/spray-routing/path-directives/pathmatcher-dsl/). RestMagic uses this DSL to define the endpoints that will service requests.

In the case of `SimpleRestErrorConfig`, the `apiPath` is composed of *String* elements separated by the special */* character.

Please note that it is not required to use a leading */* character.

The test classes contained in [src/test/scala/com/github/damianmcdonald/restmagic/testapi](https://github.com/damianmcdonald/rest-magic/tree/master/src/test/scala/com/github/damianmcdonald/restmagic/testapi) containing many examples defining endpoints using [spray.routing.PathMatcher0].

Example:
```scala
apiPath = "restmagic" / "simplerest" / "error"
```

### errorCode

`errorCode` is a required parameter of type [spray.http.StatusCodes](http://spray.io/documentation/1.1-SNAPSHOT/api/index.html#spray.http.StatusCodes$).

This is the Http error status code that will be returned to the client.

### errorMessage

`errorMessage` is a required parameter of type `String`.

This is the error text message that will be included with the Http error status code that will be returned to the client.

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
displayUrl = "/restmagic/simplerest/error"
```






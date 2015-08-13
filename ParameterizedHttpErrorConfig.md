1. <a href="#overview">Overview</a>
1. <a href="#declaration">Declaring a ParameterizedHttpErrorConfig</a>
1. <a href="#parameters">API Parameters</a>

<a name="overview" />
## Overview

ParameterizedHttpErrorConfig:

* creates an endpoint that supports a single parameter (either as a query string parameter or as part of form data).
* supports the http verbs: `GET`, `POST`, `PUT`, `DELETE`.
* responds with one of the Http Status Codes as defined in [StatusCodes](http://spray.io/documentation/1.1-SNAPSHOT/api/index.html#spray.http.StatusCodes$).

<a name="declaration" />
## Declaring a ParameterizedHttpErrorConfig
	
[com.github.damianmcdonald.restmagic.configurators.ParameterizedHttpErrorConfig](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/ParameterizedHttpErrorConfig.scala)

```scala
import com.github.damianmcdonald.restmagic.configurators._
import com.github.damianmcdonald.restmagic.configurators.FormMode._
import com.github.damianmcdonald.restmagic.configurators.ServeMode._
import com.github.damianmcdonald.restmagic.configurators.utils.ConfiguratorUtils
import com.github.damianmcdonald.restmagic.system.RegistrableMock
import spray.http.HttpMethods._
import spray.http.StatusCodes._
import spray.routing.Directives._

class MyMockApi extends RegistrableMock with ConfiguratorUtils {

  private val parameterizedHttpErrorConfigApi = ParameterizedHttpErrorConfig(
    httpMethod = POST,
    apiPath = "restmagic" / "parameterizedhttp" / "error",
    responseData = Map(
      "1" -> ErrorCode(BadRequest, "RestMagic BadRequest error"),
      "2" -> ErrorCode(BandwidthLimitExceeded, "RestMagic BandwidthLimitExceeded error"),
      "3" -> ErrorCode(GatewayTimeout, "RestMagic GatewayTimeout error"),
      "4" -> ErrorCode(NetworkConnectTimeout, "RestMagic NetworkConnectTimeout error"),
      "5" -> ErrorCode(RequestUriTooLong, "RestMagic RequestUriTooLong error")
    ),
    paramName = "errorId",
    serveMode = ByParam(),
    formMode = ByFormData(),
    displayName = "Parameterized Http Error Post by form data",
    displayUrl = "restmagic/parameterizedhttp/error"
  )

  def getApiConfig: List[RootApiConfig] = {
    List(
      parameterizedHttpErrorConfigApi
    )
  }

}
```

This example will create a RESTful web service that:

* creates an endpoint at 

  [http://localhost:8085/restmagic/parameterizedhttp/error](http://localhost:8085/restmagic/parameterizedhttp/error)
* accepts http verb `POST` requests with FormData containing a parameter named *errorId*
* responds with the Http error code contained in the `responseData` Map where the supplied *errorId* value equals a Map key.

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

The `apiPath` is composed of *String* elements separated by the special */* character.

Please note that it is not required to use a leading */* character.

The test classes in [testapi](https://github.com/damianmcdonald/rest-magic/tree/master/src/test/scala/com/github/damianmcdonald/restmagic/testapi) contain examples defining endpoints using [spray.routing.PathMatcher0](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.routing.PathMatcher).

Example:
```scala
apiPath = "restmagic" / "example" / "path"
```

### responseData

`responseData` is a required parameter of type `Map[String, ErrorCode]`.

The Map structure is of format `(key -> errorcode)` where key is the parameter captured from the url (see `apiPath`) and data is the [ErrorCode](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/MockApiConfig.scala) value that corresponds to the key.

Example:
```scala
responseData = Map(
  "1" -> ErrorCode(BadRequest, "RestMagic BadRequest error"),
  "2" -> ErrorCode(BandwidthLimitExceeded, "RestMagic BandwidthLimitExceeded error"),
  "3" -> ErrorCode(GatewayTimeout, "RestMagic GatewayTimeout error"),
  "4" -> ErrorCode(NetworkConnectTimeout, "RestMagic NetworkConnectTimeout error"),
  "5" -> ErrorCode(RequestUriTooLong, "RestMagic RequestUriTooLong error")
)
```

### paramName

`paramName` is a required parameter of type `String`.

It defines the named query string/form data parameter that will be captured from the Url.

When the `serveMode` is set to `ByParam`, the captured value will be used as the Map key to retrieve the value to be returned.

### serveMode

`serveMode` is a required parameter of type [ServeModeType](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/MockApiConfig.scala).

Supported `ServeModeType`:

* `Singular`

  This mode will result in the mock returning the first (and only) entry contained in the `responseData` Map.

* `Random`

  This mode will result in the mock returning a random entry from the `responseData` Map.

* `ByParam`

  This mode will result in the mock returning the `responseData` Map value where the captured parameter value corresponds to the `responseData` Map key.

* `CustomStrategy(strategy: (String, Map[String, String]) => String)`

  This mode wil result in the mock applying the `strategy` function to the captured parameter value and `responseData` Map. This mode can be used when custom behaviour is required.

Example:
```scala
dataMode = ByParam()
```

### formMode

`formMode` is a required parameter of type [FormModeType](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/MockApiConfig.scala).

Supported `FormModeType`:

* `ByQueryString`

  This mode will result in the mock capturing the named query string parameter (as defined by `paramName`) from a url with format:

```
// In this example the value 2 would be captured.
http://localhost/restmagic/character?characterId=2
```

* `ByFormData`

  This mode will result in the mock capturing the named form data parameter (as defined by `paramName`)  from a url request that contains form parameters:

```
// In this example the value 2 would be captured
http://localhost/restmagic/character
characterId=2 (as form data)
```

Example:
```scala
dataMode = ByParam()
```

### displayName

`displayName` is an optional parameter of type `String`.

RestMagic contains a registry detailing every mock service.

The registry can be accessed at: 

[http://localhost:8085/restmagic/registry/registry.html](http://localhost:8085/restmagic/registry/registry.html)

The `displayName` defines the name that will be shown in the RestMagic registry.

Example:
```scala
displayName = "My Rest Api"
```

### displayUrl

`displayUrl` is an optional parameter of type `String`.

RestMagic contains a registry detailing every mock service.

The registry can be accessed at: 

[http://localhost:8085/restmagic/registry/registry.html](http://localhost:8085/restmagic/registry/registry.html)

The `displayUrl` defines the friendly url that will be shown in the RestMagic registry.

Example:
```scala
displayUrl = "/restmagic/example/path"
```






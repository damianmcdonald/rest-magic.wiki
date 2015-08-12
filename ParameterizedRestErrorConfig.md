1. <a href="#overview">Overview</a>
1. <a href="#declaration">Declaring a ParameterizedRestErrorConfig</a>
1. <a href="#parameters">API Parameters</a>

<a name="overview" />
## Overview

`ParameterizedRestErrorConfig` creates an endpoint that supports a parameter and responds with one of the Http Status Codes as defined in [StatusCodes](http://spray.io/documentation/1.1-SNAPSHOT/api/index.html#spray.http.StatusCodes$).

`ParameterizedRestErrorConfig` supports the http verbs: `GET`, `POST`, `PUT`, `DELETE`.

<a name="declaration" />
## Declaring a ParameterizedRestErrorConfig
	
[com.github.damianmcdonald.restmagic.configurators.ParameterizedRestErrorConfig](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/ParameterizedRestErrorConfig.scala)

```scala
import com.github.damianmcdonald.restmagic.configurators._
import com.github.damianmcdonald.restmagic.configurators.DataMode._
import com.github.damianmcdonald.restmagic.configurators.ServeMode._
import com.github.damianmcdonald.restmagic.system.RegistrableMock
import spray.http.MediaTypes._
import spray.http.StatusCodes._
import spray.routing.Directives._
import com.github.damianmcdonald.restmagic.configurators.utils.ConfiguratorUtils
import shapeless.HList
import spray.http.HttpMethods._

class MyMockApi extends RegistrableMock with ConfiguratorUtils {

  private val parameterizedRestErrorApi = ParameterizedRestErrorConfig(
    httpMethod = GET,
    apiPath = "restmagic" / "parameterizedrest" / "error" / MATCH_PARAM,
    responseData = Map(
      "1" -> ErrorCode(BadRequest, "RestMagic BadRequest error"),
      "2" -> ErrorCode(BandwidthLimitExceeded, "RestMagic BandwidthLimitExceeded error"),
      "3" -> ErrorCode(GatewayTimeout, "RestMagic GatewayTimeout error"),
      "4" -> ErrorCode(NetworkConnectTimeout, "RestMagic NetworkConnectTimeout error"),
      "5" -> ErrorCode(RequestUriTooLong, "RestMagic RequestUriTooLong error")
    ),
    serveMode = ByParam(),
    displayName = "Parameterized Rest Error",
    displayUrl = "restmagic/parameterizedrest/error/{{errorId}}"
  )

  def getApiConfig: List[RootApiConfig] = {
    List(
      parameterizedRestErrorApi
    )
  }

}
```

This example will create a RESTful web service that:

* creates an endpoint at 

  [http://locahost:8085/restmagic/parameterizedrest/error/{{errorId}}](http://locahost:8085/restmagic/parameterizedrest/error/{{errorId}})
* accepts http verb `GET` requests
* produces a Http error that corresponds to the provided *errorId* parameter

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

`apiPath` is a required parameter of type [spray.routing.PathMatcher[String]](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.routing.PathMatcher).

Spray provides a powerful [Path Matching DSL](http://spray.io/documentation/1.2.2/spray-routing/path-directives/pathmatcher-dsl/). RestMagic uses this DSL to define the endpoints that will service requests.

In the case of `ParameterizedRestConfig`, the `apiPath` is composed of *String* elements separated by the special */* character and ending with either `MATCH_PARAM` or `MATCH_ANY`.

#### MATCH_PARAM

`MATCH_PARAM` will capture the content that appears following the final */*.

Consider the following: 

```
apiPath     = "restmagic" / "welcome" / MATCH_PARAM
url request = http://localhost/restmagic/welcome/english
```

The `ParameterizedRestConfig` mock will capture the value *english* from this Url request, as the `MATCH_PARAM` directive declares that the value after the final */* should be captured.

The value *english* will then be used as the Map entry key and the value that corresponds to this Map key (as defined in `responseData`) will be returned to the client.

#### MATCH_ANY

`MATCH_ANY` will match any content that appears following the final */*.

Consider the following: 

```
apiPath     = "restmagic" / "welcome" / MATCH_ANY
url request = http://localhost/restmagic/welcome/some/really/long/url
```

This Url request will be matched as the `MATCH_ANY` directive declares that *any* paths that appear after the final */* will be matched.

Please note that it is not required to use a leading */* character.

The test classes contained in [src/test/scala/com/github/damianmcdonald/restmagic/testapi](https://github.com/damianmcdonald/rest-magic/tree/master/src/test/scala/com/github/damianmcdonald/restmagic/testapi) contain many examples defining endpoints using [spray.routing.PathMatcher[String]](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.routing.PathMatcher).

Example:
```scala
apiPath = "restmagic" / "welcome" / MATCH_PARAM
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

### serveMode

`serveMode` is a required parameter of type [com.github.damianmcdonald.restmagic.configurators.ServeModeType](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/MockApiConfig.scala).

Supported `ServeModeType`:

* `Singular`

  This mode will result in the mock returning the first (and only) entry contained in the `responseData` Map.

* `Random`

  This mode will result in the mock returning a random entry from the `responseData` Map.

* `ByParam`

  This mode will result in the mock returning the `responseData` Map value where the captured parameter value equals the `responseData` Map Key.

Example:
```scala
dataMode = ByParam()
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
displayUrl = "/restmagic/simplerest/error"
```






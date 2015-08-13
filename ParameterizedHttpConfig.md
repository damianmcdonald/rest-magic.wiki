1. <a href="#overview">Overview</a>
1. <a href="#declaration">Declaring a ParameterizedHttpConfig</a>
1. <a href="#parameters">API Parameters</a>

<a name="overview" />
## Overview

ParameterizedHttpConfig:

* creates an endpoint that supports a single parameter either as a query string parameter or as part of form data).
* supports the http verbs: `GET`, `POST`, `PUT`, `DELETE`.
* responds with one of the IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).
* responds with literal content or the content of a file stub.

<a name="declaration" />
## Declaring a ParameterizedHttpConfig
	
[com.github.damianmcdonald.restmagic.configurators.ParameterizedHttpConfig](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/ParameterizedHttpConfig.scala)

```scala
import com.github.damianmcdonald.restmagic.configurators.DataMode._
import com.github.damianmcdonald.restmagic.configurators.ServeMode._
import com.github.damianmcdonald.restmagic.configurators._
import com.github.damianmcdonald.restmagic.system.RegistrableMock
import com.github.damianmcdonald.restmagic.configurators.FormMode.{ ByFormData, ByQueryString }
import spray.http.HttpMethods._
import spray.http.MediaTypes._
import spray.routing.Directives._
import spray.http.StatusCodes._
import com.github.damianmcdonald.restmagic.configurators.utils.ConfiguratorUtils

class MyMockApi extends RegistrableMock with ConfiguratorUtils {

   private val parameterizedHttpApi = ParameterizedHttpConfig(
    httpMethod = GET,
    apiPath = "restmagic" / "character",
    produces = `application/json`,
    dataMode = Inline(),
    responseData = Map(
      "1" -> """{ "character": "Luke Skywalker" }""",
      "2" -> """{ "character": "Darth Vader" }""",
      "3" -> """{ "character": "Yoda" }""",
      "4" -> """{ "character": "Han Solo" }""",
      "5" -> """{ "character": "Chewbacca" }"""
    ),
    paramName = "characterId",
    serveMode = ByParam(),
    formMode = ByQueryString(),
    validate = true,
    displayName = "Parameterized Http with characterId parameter",
    displayUrl = "/restmagic/character?characterId={{characterId}}"
  )

  override def getApiConfig = {
    List(
      parameterizedHttpApi
    )
  }

}
```

This example will create a RESTful web service that:

* creates an endpoint at 

  [http://localhost:8085/restmagic/welcome?characterId={{characterId}}](http://localhost:8085/restmagic/welcome?characterId={{characterId}})
* accepts http verb `GET` requests
* produces a response of the MIME type `application/json`
* responds with the content contained in the `responseData` Map where the supplied *characterId* value equals a Map key.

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

### produces

`produces` is a required parameter of type [spray.http.MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

RestMagic supports the IANA MIME media types as defined in [spray.http.MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

The data that your mock service responds with, as defined by parameter `responseData`, should match the type defined via `produces`. 

Example:
```scala
produces = `application/json`
```

### dataMode

`dataMode` is a required parameter of type [DataModeType](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/MockApiConfig.scala).

Supported `DataModeType`:

* `Inline`

  This mode will result in the mock returning the literal data defined by the `responseData` parameter.

* `FileStub`

  This mode will result in the mock interpreting the data defined by the `responseData` parameter as a file system path. The content of the file will be loaded and optionally validated if the `validate` parameter is set to `true`. The mock will return the content of the file as the response to the client. See [[Configuration]] to learn how RestMagic handles file resource locations.

Example:
```scala
dataMode = Inline()
```

### responseData

`responseData` is a required parameter of type `Map[String, String]`.

The Map structure is of format `(key -> value)` where key is the parameter captured from the url (see `apiPath`) and data is the value that corresponds to the key.

The value can either be literal content to be returned to the client or a file system path.

The `dataMode` parameter is used to define whether `responseData` is interpreted literally or as a file system path.

Example:
```scala
responseData = Map(
  "english" -> """{ "response": "Hello World" }""",
  "turkish" -> """{ "response": "Merhaba Dunya" }""",
  "italian" -> """{ "response": "Salve Mondo" }""",
  "spanish" -> """{ "response": "Hola Mundo" }""",
  "german" -> """{ "response": "Halo Welt" }"""
),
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

### validate

`validate` is an optional parameter of type `Boolean`.

The `validate` parameter is used to define whether the data contained within `responseData` (either the literal content or the content of the referenced data stub) should be structurally validated.

Only JSON, XML and HTML formats support validation.

Example:
```scala
validate = true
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






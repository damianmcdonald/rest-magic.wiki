1. <a href="#overview">Overview</a>
1. <a href="#declaration">Declaring a ParameterizedRestConfig</a>
1. <a href="#parameters">API Parameters</a>

<a name="overview" />
## Overview

`ParameterizedHttpConfig` is used to create an endpoint that supports a single parameter (either as a query string parameter or as part of form data) and responds with one of the IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

`ParameterizedHttpConfig` supports the http verbs: `GET`, `POST`, `PUT`, `DELETE`. 

<a name="declaration" />
## Declaring a ParameterizedHttpConfig
	
`com.github.damianmcdonald.restmagic.configurators.ParameterizedHttpConfig`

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

* creates an endpoint at protocol://hostname:port/restmagic/welcome?characterId={{characterId}}
* accepts http verb `GET` requests
* produces a response of the MIME type `application/json`
* responds with the content contained in the `responseData` Map where the supplied *characterId* value equals the Map entry key.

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

### produces

`produces` is a required parameter of type [spray.http.MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

RestMagic supports the IANA MIME media types as defined in [spray.http.MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

The data that your mock service responds with, as defined by parameter `responseData`, should match the type defined via `produces`. 

Example:
```scala
produces = `application/json`
```

### dataMode

`dataMode` is a required parameter of type [com.github.damianmcdonald.restmagic.configurators.DataModeType](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/MockApiConfig.scala).

Valid `DataModeType`'s that are supported by `SimpleRestConfig` are:

* `Inline`

  This mode will result in the `SimpleRestConfig` mock returning the literal data defined by the   `responseData` parameter.
* `FileStub`

  This mode will result in the `SimpleRestConfig` mock interpreting the data defined by the `responseData` parameter as a file system path to a data stub. The content of the file will be loaded and optionally validated if the `validate` parameter is set to `true`. The mock will return the content of the file as the response to the client.

Example:
```scala
dataMode = Inline()
```

### responseData

`responseData` is a required parameter of type `Map[String, String]`.

The Map structure is of format `(key -> value)` where key is the parameter captured from the url (see `apiPath`) and data is the value that corresponds to the key.

The value can either be literal content to be returned to the client or a file system path to a data stub.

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

`protocol://hostname:port/restmagic/registry/registry.html`.

The `displayName` defines the name that will be shown in the RestMagic registry for this mock.

Example:
```scala
displayName = "My Rest Api"
```

### displayUrl

`displayUrl` is an optional parameter of type `String`.

RestMagic contains a registry detailing every mock service.

The registry can be accessed at: 

`protocol://hostname:port/restmagic/registry/registry.html`.

The `displayUrl` defines the firendly url that will be shown in the RestMagic registry for this mock.

Example:
```scala
// for a MATCH_PARAM apiPath
displayUrl = "/restmagic/welcome/{{parameter}}"

// for a MATCH_ANY apiPath
displayUrl = "/restmagic/welcome/**"
```






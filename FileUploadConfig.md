1. <a href="#overview">Overview</a>
1. <a href="#declaration">Declaring a FileUploadConfig</a>
1. <a href="#parameters">API Parameters</a>

<a name="overview" />
## Overview

`FileUploadConfig` creates an endpoint that accepts `multipart/form-data` containing a binary file and responds with one of the IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

`FileUploadConfig` supports the http verbs: `GET`, `POST`, `PUT`, `DELETE`.

<a name="declaration" />
## Declaring a FileUploadConfig
	
[com.github.damianmcdonald.restmagic.configurators.FileUploadConfig](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/FileUploadConfig.scala)

```scala
import com.github.damianmcdonald.restmagic.configurators._
import com.github.damianmcdonald.restmagic.configurators.DataMode._
import com.github.damianmcdonald.restmagic.configurators.ServeMode._
import com.github.damianmcdonald.restmagic.configurators.SimpleRestConfig
import com.github.damianmcdonald.restmagic.system.RegistrableMock
import spray.http.MediaTypes._
import spray.http.StatusCodes
import spray.routing.Directives._
import spray.http.StatusCodes._
import spray.http.HttpMethods._

class FileUploadTestApi extends RegistrableMock {

  private val fileUploadApi = FileUploadConfig(
    httpMethod = POST,
    apiPath = "restmagic / "fileupload",
    produces = `application/json`,
    dataMode = Inline(),
    responseData = """{ "status": "success" }""",
    fileParamName = "myfile",
    validate = true,
    displayName = "File Upload example",
    displayUrl = "/restmagic/fileupload"
  )

  def getApiConfig: List[RootApiConfig] = {
    List(
      fileUploadApi
    )
  }

}
```

This example will create a RESTful web service that:

* creates an endpoint at 

  [http://locahost:8085/restmagic/fileupload](http://locahost:8085/restmagic/fileupload)
* accepts http verb `POST` requests
* expects a `multipart/form-data` submission containing a binary file where the multipart file name is *myfile*
* produces a response of the MIME type `application/json`
* responds with the content { "status": "success" }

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

In the case of `FileUploadConfig`, the `apiPath` is composed of *String* elements separated by the special */* character.

Please note that it is not required to use a leading */* character.

The test classes contained in [src/test/scala/com/github/damianmcdonald/restmagic/testapi](https://github.com/damianmcdonald/rest-magic/tree/master/src/test/scala/com/github/damianmcdonald/restmagic/testapi) containing many examples defining endpoints using [spray.routing.PathMatcher0].

Example:
```scala
apiPath = "restmagic" / "fileupload"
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

Supported `DataModeType`'s:

* `Inline`

  This mode will result in the mock returning the literal data defined by the `responseData` parameter.

* `FileStub`

  This mode will result in the mock interpreting the data defined by the `responseData` parameter as a file system path to a data stub. The content of the file will be loaded and optionally validated if the `validate` parameter is set to `true`. The mock will return the content of the file as the response to the client.

Example:
```scala
dataMode = Inline()
```

### fileParamName

`fileParamName` is a required parameter of type `String`.

It defines the name that will be used to refer to the binary file part of the `multipart/form-data` upload submission.

```
fileParamName = "myfile"
```

### responseData

`responseData` is a required parameter of type `String`.

It can either be literal content to be returned to the client or a file system path to a data stub.

The `dataMode` parameter is used to define whether `responseData` is interpreted literally or as a file system path.

Example:
```scala
responseData = """{ "status": "success" }"""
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

The `displayName` defines the name that will be shown in the RestMagic registry for this mock.

Example:
```scala
displayName = "File Upload example"
```

### displayUrl

`displayUrl` is an optional parameter of type `String`.

RestMagic contains a registry detailing every mock service.

The registry can be accessed at: 

[http://localhost:8085/restmagic/registry/registry.html](http://localhost:8085/restmagic/registry/registry.html)

The `displayUrl` defines the firendly url that will be shown in the RestMagic registry for this mock.

Example:
```scala
displayUrl = "/restmagic/fileupload"
```






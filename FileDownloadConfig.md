1. <a href="#overview">Overview</a>
1. <a href="#declaration">Declaring a FileDownloadConfig</a>
1. <a href="#parameters">API Parameters</a>

<a name="overview" />
## Overview

`FileDownloadConfig` creates an endpoint that does not support parameters and responds with one of the binary `application` IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

`FileDownloadConfig` supports the http verbs: `GET`, `POST`, `PUT`, `DELETE`.

<a name="declaration" />
## Declaring a FileDownloadConfig
	
[com.github.damianmcdonald.restmagic.configurators.FileDownloadConfig](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/FileDownloadConfig.scala)

```scala
import com.github.damianmcdonald.restmagic.configurators.BinaryMode._
import com.github.damianmcdonald.restmagic.configurators._
import com.github.damianmcdonald.restmagic.system.RegistrableMock
import com.sun.xml.internal.ws.api.message.AttachmentEx
import spray.http.HttpMethods._
import spray.http.MediaTypes._
import spray.routing.Directives._

class FileDownloadTestApi extends RegistrableMock {

  private val fileDownloadApi = FileDownloadConfig(
    httpMethod = GET,
    apiPath = "restmagic" / "filedownload",
    produces = `application/pdf`,
    filePath = "/sample.pdf",
    binaryMode = Attachment(),
    displayName = "File Download example",
    displayUrl = "/restmagic/filedownload"
  )

  def getApiConfig: List[RootApiConfig] = {
    List(
      fileDownloadApi
    )
  }

}
```

This example will create a RESTful web service that:

* creates an endpoint at 

  [http://locahost:8085/restmagic/welcomefiledownload](http://locahost:8085/restmagic/filedownload)
* accepts http verb `GET` requests
* produces a response of the MIME type `application/pdf`
* responds with the binary file; *sample.pdf*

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

In the case of `FileDownloadConfig`, the `apiPath` is composed of *String* elements separated by the special */* character.

Please note that it is not required to use a leading */* character.

The test classes contained in [src/test/scala/com/github/damianmcdonald/restmagic/testapi](https://github.com/damianmcdonald/rest-magic/tree/master/src/test/scala/com/github/damianmcdonald/restmagic/testapi) containing many examples defining endpoints using [spray.routing.PathMatcher0].

Example:
```scala
apiPath = "restmagic" / "filedownload"
```

### produces

`produces` is a required parameter of type [spray.http.MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

RestMagic supports the IANA MIME media types as defined in [spray.http.MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

The data that your mock service responds with, as defined by parameter `responseData`, should match the type defined via `produces`. 

Example:
```scala
produces = `application/pdf`
```

### filePath

`filePath` is a required parameter of type `String`.

It refers to the file system path to the binary file that will be returned by this mock.

See [[Conventions and Configuration]] in order to understand the locations that will be searched for the binary file.

Example:
```scala
filePath = "/sample.pdf"
```

### binaryMode

`binaryMode` is a required parameter of type [com.github.damianmcdonald.restmagic.configurators.BinaryModeType](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/MockApiConfig.scala).

Supported `BinaryModeType`:

* `Attachement`

  This mode will result in the mock returning the literal data defined by the `responseData` parameter.

* `FileStub`

  This mode will result in the mock interpreting the data defined by the `responseData` parameter as a file system path to a data stub. The content of the file will be loaded and optionally validated if the `validate` parameter is set to `true`. The mock will return the content of the file as the response to the client.

Example:
```scala
dataMode = Inline()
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
displayUrl = "/restmagic/welcome"
```






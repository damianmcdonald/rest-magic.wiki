1. <a href="#overview">Overview</a>
1. <a href="#declaration">Declaring a FileDownloadConfig</a>
1. <a href="#parameters">API Parameters</a>

<a name="overview" />
## Overview

FileDownloadConfig:

* creates a simple endpoint that does not support parameters.
* supports the http verbs: `GET`, `POST`, `PUT`, `DELETE`.
* responds with one of the binary `application` IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

<a name="declaration" />
## Declaring a FileDownloadConfig
	
[com.github.damianmcdonald.restmagic.configurators.FileDownloadConfig](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/FileDownloadConfig.scala)

```scala
import com.github.damianmcdonald.restmagic.configurators._
import com.github.damianmcdonald.restmagic.configurators.utils.ConfiguratorUtils
import com.github.damianmcdonald.restmagic.system.RegistrableMock
import spray.http.HttpMethods._
import spray.http.MediaTypes._
import spray.routing.Directives._

class MyMockApi extends RegistrableMock with ConfiguratorUtils {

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

  [http://locahost:8085/restmagic/welcome/filedownload](http://locahost:8085/restmagic/filedownload)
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

### filePath

`filePath` is a required parameter of type `String`.

It refers to the file system path to the binary file that will be returned by this mock.

See [[Configuration]] to learn how RestMagic handles file resource locations.

Example:
```scala
filePath = "/sample.pdf"
```

### binaryMode

`binaryMode` is a required parameter of type [BinaryModeType](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/configurators/MockApiConfig.scala).

Supported `BinaryModeType`:

* `Attachment`

  This mode will result in the `Content-Disposition` response header being set to *Attachment*.
 
  In general, when using the `Attachment` mode the browser will prompt the user to save the file.

* `Inline`

  This mode will result in the `Content-Disposition` response header being set to *Inline*.
 
  In general, when using the `Inline` mode the browser will attempt to open the file within the browser.

Example:
```scala
binaryMode = Attachment()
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






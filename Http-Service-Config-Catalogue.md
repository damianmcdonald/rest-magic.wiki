## Http Service Configuration Catalogue

RestMagic provides a catalogue of Http service configurations that are intended to cover all (hopefully!) of your API needs.

Core Configurations

1. <a href="#SimpleRestConfig">SimpleRestConfig</a>
1. <a href="#ParameterizedRestConfig">ParameterizedRestConfig</a>
1. <a href="#ParameterizedHttpConfig">ParameterizedHttpConfig</a>
1. <a href="#FileUploadConfig">FileUploadConfig</a>
1. <a href="#FileDownloadConfig">FileDownloadConfig</a>
1. <a href="#AuthenticateConfig">AuthenticateConfig</a>

Error Configurations

1. <a href="#SimpleRestErrorConfig">SimpleRestErrorConfig</a>
1. <a href="#ParameterizedRestErrorConfig">ParameterizedRestErrorConfig</a>
1. <a href="#ParameterizedHttpErrorConfig">ParameterizedHttpErrorConfig</a>
1. <a href="#FileUploadErrorConfig">FileUploadErrorConfig</a>

## Core Configurations

<a name="SimpleRestConfig" />
### [[SimpleRestConfig]]

**Description**:

Creates an endpoint that does not support parameters and responds with one of the IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

**Config Object**:
	
`com.github.damianmcdonald.restmagic.configurators.SimpleRestConfig`

**Service Provided**:
	
Http Verbs:	`GET`\|`POST`\|`PUT`\|`DELETE` 

Example Url:	[[http://myapp/myservice]]

**Example declaration**:
```scala
private val simpleRestApi = SimpleRestConfig(
  httpMethod = GET,
  apiPath = "examples" / "simplerest",
  produces = `application/json`,
  dataMode = Inline(),
  responseData = """{ "response": "Hello World" }""",
  validate = true,
  displayName = "Simple Rest example",
  displayUrl = "/examples/simplerest"
)
```

<a name="ParameterizedRestConfig" />
### [[ParameterizedRestConfig]]

**Description**:

Creates an endpoint that supports a single parameter and responds with one of the IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

**Config Object**:	

`com.github.damianmcdonald.restmagic.configurators.ParameterizedRestConfig`

**Service Provided**:
	
Http Verbs:	`GET`\|`POST`\|`PUT`\|`DELETE` 

Example Url:	[[http://myapp/myservice/{{parameter}}]]

**Example declaration**:
```scala
private val parameterizedRestApi = ParameterizedRestConfig(
  httpMethod = GET,
  apiPath = rootApiPath / "examples" / "parameterizedrest" / MATCH_PARAM,
  produces = `application/json`,
  dataMode = Inline(),
  responseData = Map(
    "english" -> """{ "response": "Hello World" }""",
    "turkish" -> """{ "response": "Merhaba Dunya" }""",
    "italian" -> """{ "response": "Salve Mondo" }""",
    "spanish" -> """{ "response": "Hola Mundo" }""",
    "german" -> """{ "response": "Halo Welt" }"""
  ),
  serveMode = ByParam(),
  validate = true,
  displayName = "Parameterized Rest example",
  displayUrl = "/examples/parameterizedrest/{{parameter}}"
)
```

<a name="ParameterizedHttpConfig" />
### [[ParameterizedHttpConfig]]

**Description**:

Creates an endpoint that supports a query string or form parameter and responds with one of the IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

**Config Object**:	

`com.github.damianmcdonald.restmagic.configurators.ParameterizedHttpConfig`

**Service Provided**:
	
Http Verbs:	`GET`\|`POST`\|`PUT`\|`DELETE` 

Example Url:	[[http://myapp/myservice?parameterName=parameterValue]]

**Example declaration**:
```scala
private val parameterizedHttpApi = ParameterizedHttpConfig(
  httpMethod = POST,
  apiPath = rootApiPath / "examples" / "parameterizedhttp" / "querystring",
  produces = `application/json`,
  dataMode = Inline(),
  responseData = Map(
    "1" -> """{ "response": "Hello World" }""",
    "2" -> """{ "response": "Merhaba Dunya" }""",
    "3" -> """{ "response": "Salve Mondo" }""",
    "4" -> """{ "response": "Hola Mundo" }""",
    "5" -> """{ "response": "Halo Welt" }"""
  ),
  paramName = "langId",
  serveMode = ByParam(),
  formMode = ByQueryString(),
  validate = true,
  displayName = "Parameterized Http example",
  displayUrl = "/examples/parameterizedhttp/querystring?langId={{langId}}"
)
```

<a name="FileUploadConfig" />
### [[FileUploadConfig]]

**Description**:

Creates an endpoint that supports a `multipart/form-data` binary upload and responds with one of the IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

**Config Object**:	

`com.github.damianmcdonald.restmagic.configurators.FileUploadConfig`

**Service Provided**:
	
Http Verbs:	`GET`\|`POST`\|`PUT`\|`DELETE`

Example Url:	[[http://myapp/myservice]]

Url Payload: (`multipart/form-data` containing binary data)

**Example declaration**:
```scala
private val fileUploadApi = FileUploadConfig(
  httpMethod = POST,
  apiPath = "examples" / "fileupload",
  produces = `application/json`,
  dataMode = Inline(),
  responseData = """{ "status": "success" }""",
  fileParamName = "myfile",
  validate = true,
  displayName = "File Upload example",
  displayUrl = "/examples/fileupload"
)
```

<a name="FileDownloadConfig" />
### [[FileDownloadConfig]]

**Description**:

Creates an endpoint that supports a binary download and responds with one of the binary `application` IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

**Config Object**:	

`com.github.damianmcdonald.restmagic.configurators.FileDownloadConfig`

**Service Provided**:
	
Http Verbs:	`GET`\|`POST`\|`PUT`\|`DELETE`

Example Url:	[[http://myapp/myservice]] 

**Example declaration**:
```scala
private val fileDownloadApi = FileDownloadConfig(
  httpMethod = GET,
  apiPath = "examples" / "filedownload",
  produces = `application/pdf`,
  filePath = "/sample.pdf",
  binaryMode = Attachment(),
  displayName = "File Download example",
  displayUrl = "/examples/filedownload"
)
```

<a name="AuthenticateConfig" />
### [[AuthenticateConfig]]

**Description**:

Creates an endpoint that supports basic http authentication and authorization and responds with one of the IANA MIME media types as defined in [MediaTypes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.MediaTypes$).

**Config Object**:	

`com.github.damianmcdonald.restmagic.configurators.AuthenticateConfig`

**Service Provided**:
	
Http Verbs:	`GET`\|`POST`\|`PUT`\|`DELETE`

Example Url:	[[http://myapp/myservice]] 

Url Payload:

json:
```json
{ 
  "username": "myUsername", 
  "password": "myPassword" 
}
```

header:
```json
{ 
  "Authorization": "Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==" 
}
```

**Example declaration**:
```scala
private val authenticateApi = AuthenticateConfig(
  httpMethod = POST,
  securePathPrefix = rootApiPath / "examples" / "logon",
  authenticatePath = "authenticate",
  authorizePath = "authorize",
  credentials = Map("luke" -> "12345", "han" -> "qwerty", "chewy" -> "zxcvb", "yoda" -> "654321"),
  authorizedUsers = List("luke", "yoda"),
  produces = `application/json`,
  authenticateResponseData = """{ "status": "authenticated" }""",
  authorizeResponseData = """{ "status": "authorized" }""",
  displayName = "Authenticate example",
  displayUrl = "/examples/logon"
)
```

## Error Configurations

<a name="SimpleRestErrorConfig" />
### [[SimpleRestErrorConfig]]

**Description**:

Creates an endpoint that does not support parameters and responds with Http error codes as defined in [StatusCodes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.StatusCodes$).

**Config Object**:	

`com.github.damianmcdonald.restmagic.configurators.SimpleRestErrorConfig`

**Service Provided**:
	
Http Verbs:	`GET`\|`POST`\|`PUT`\|`DELETE` 

Example Url:	[[http://myapp/myservice]]

**Example declaration**:
```scala
private val simpleRestErrorApi = SimpleRestErrorConfig(
  httpMethod = GET,
  apiPath = "examples" / "simplerest" / "error",
  errorCode = InternalServerError,
  errorMessage = "Example of 500 Internal Server Error from RestMagic",
  displayName = "Simple Rest Error example",
  displayUrl = "/examples/simplerest/error"
)
```

<a name="ParameterizedRestErrorConfig" />
### [[ParameterizedRestErrorConfig]]

**Description**:

Creates an endpoint that supports a single parameter and responds with Http error codes as defined in [StatusCodes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.StatusCodes$).

**Config Object**:	

`com.github.damianmcdonald.restmagic.configurators.ParameterizedRestErrorConfig`

**Service Provided**:
	
Http Verbs:	`GET`\|`POST`\|`PUT`\|`DELETE` 

Example Url:	[[http://myapp/myservice/{{parameter}}]]

**Example declaration**:
```scala
private val parameterizedRestErrorApi = ParameterizedRestErrorConfig(
  httpMethod = GET,
  apiPath = "examples" / "parameterizedrest" / "error" / MATCH_PARAM,
  responseData = Map(
    "1" -> ErrorCode(BadRequest, "RestMagic BadRequest error"),
    "2" -> ErrorCode(BandwidthLimitExceeded, "RestMagic BandwidthLimitExceeded error"),
    "3" -> ErrorCode(GatewayTimeout, "RestMagic GatewayTimeout error"),
    "4" -> ErrorCode(NetworkConnectTimeout, "RestMagic NetworkConnectTimeout error"),
    "5" -> ErrorCode(RequestUriTooLong, "RestMagic RequestUriTooLong error")
  ),
  serveMode = ByParam(),
  displayName = "Parameterized Rest Error by param",
  displayUrl = "/examples/parameterizedrest/error/{{errorId}}"
)
```

<a name="ParameterizedHttpErrorConfig" />
### [[ParameterizedHttpErrorConfig]]

**Description**:

Creates an endpoint that supports a query string or form parameter and responds with Http error codes as defined in [StatusCodes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.StatusCodes$).

**Config Object**:	

`com.github.damianmcdonald.restmagic.configurators.ParameterizedHttpErrorConfig`

**Service Provided**:
	
Http Verbs:	`GET`\|`POST`\|`PUT`\|`DELETE` 

Example Url:	[[http://myapp/myservice?parameterName=parameterValue]]

**Example declaration**:
```scala
private val parameterizedHttpErrorApi = ParameterizedHttpErrorConfig(
  httpMethod = GET,
  apiPath = "examples" / "parameterizedhttp" / "error" / "querystring",
  responseData = Map(
    "1" -> ErrorCode(BadRequest, "RestMagic BadRequest error"),
    "2" -> ErrorCode(BandwidthLimitExceeded, "RestMagic BandwidthLimitExceeded error"),
    "3" -> ErrorCode(GatewayTimeout, "RestMagic GatewayTimeout error"),
    "4" -> ErrorCode(NetworkConnectTimeout, "RestMagic NetworkConnectTimeout error"),
    "5" -> ErrorCode(RequestUriTooLong, "RestMagic RequestUriTooLong error")
  ),
  paramName = "errorId",
  serveMode = ByParam(),
  formMode = ByQueryString(),
  displayName = "Parameterized Http Error Get by query string",
  displayUrl = "/examples/parameterizedhttp/error/querystring?errorId={{errorId}}"
)
```

<a name="FileUploadErrorConfig" />
### [[FileUploadErrorConfig]]

**Description**:

Creates an endpoint that supports a `multipart/form-data` binary upload and responds with Http error codes as defined in [StatusCodes](http://spray.io/documentation/1.1-SNAPSHOT/api/#spray.http.StatusCodes$).

**Config Object**:	

`com.github.damianmcdonald.restmagic.configurators.FileUploadErrorConfig`

**Service Provided**:
	
Http Verbs:	`GET`\|`POST`\|`PUT`\|`DELETE`

Example Url:	[[http://myapp/myservice]]

Url Payload: (`multipart/form-data` containing binary data)

**Example declaration**:
```scala
private val fileUploadErrorApi = FileUploadErrorConfig(
  httpMethod = POST,
  apiPath = "examples" / "fileupload" / "error",
  errorCode = InternalServerError,
  errorMessage = "File upload has failed!",
  fileParamName = "myfile",
  displayName = "File Upload Error example",
  displayUrl = "/examples/fileupload/error"
)
```
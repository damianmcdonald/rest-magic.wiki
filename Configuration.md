1. <a href="#app-conf">application.conf</a>
1. <a href="#properties">Properties</a>

<a name="app-conf" />
## application.conf

Configuration of RestMagic is performed via [src/main/resources/application.conf](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/resources/application.conf)

```properties
# configuration options for rest-magic application
restmagic {

  # host name/ip address of server. use 0.0.0.0 to bind to all interfaces
  host = "0.0.0.0"
  
  # port number
  port = 8085
  
  # the vitual directory name to refer to static content.
  # by default, static content is served from the /src/main/resources/static directory.
  # a route is provided for an index page (as defined in static.index).
  # a route is provided for /assets which will return any content under the /src/main/resources/static/assets folder.
  # if these defaults are not sufficient, you can define the name for the static content virtual directory
  # which will result in static content being available at the name you define.
  # as an example, if you define the static.path.name property as "content" then any resources within the /src/main/resources/static 
  # directory will be served via the virtual directoy path /content.
  static.path.name = "static"
  
  # the name of the initial page to be served from the /src/main/resources/static directory
  # when a user navigates to the root of your rest-magic application.
  static.index = "index.html"
  
  # the path to the directory containing your file stubs.
  # if this value is not defined, or the defined path does not exist,
  # stubs will be served from /src/main/resources/stubs.
  # stubs must use UTF-8 encoding.
  stubs.root = ""
  
  # the path to the directory where binary file uploads are stored.
  # if this value is not defined, or the defined path does not exist,
  # binary file uploads will be stored in /src/main/resources/uploads.
  upload.root = ""
  
  # the path to the directory where binary file downloads are stored.
  # if this value is not defined, or the defined path does not exist,
  # binary file downloads will be retrieved from /src/main/resources/downloads
  downloads.root = ""
  
  # the root package to scan for classes mixing in the RegistrableMock trait
  mockapi.package = "com.github.damianmcdonald.restmagic"
}


akka {
  loglevel = ERROR
  event-handlers = ["akka.event.slf4j.Slf4jEventHandler"]
}

spray.can.server {
  request-timeout = 10s
}
```

<a name="properties" />
## Properties

[application.conf](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/resources/application.conf) contains default property configurations that are sufficient to begin using RestMagic.

These property values can be configured to allow RestMagic to operate in a customized way that better suits your environment.

The individual property entries are detailed below.

### host

The `host` property is the IPv4, IPv6 or hostname value that Restmagic should bind to.

The value *0.0.0.0* can be used to specify that RestMagic should bind to all interfaces.

### port

The `port` number on which the RestMagic server will listen for requests.

### static.path.name

`static.path.name` defines the vitual directory name from which static content will be served.

Static content is served from [src/main/resources/static](https://github.com/damianmcdonald/rest-magic/tree/master/src/main/resources/static).

A route is defined to handle the default entry path into the application. The page that will be served when a user enters the root of your RestMagic application is defined via the property `static.index`.

An additonal route is defined to handle static content assets. A client attempting to connect to the path /assets will be served content from the [src/main/resources/static/assets](https://github.com/damianmcdonald/rest-magic/tree/master/src/main/resources/static/assets) directory.

For Single Page Web Applications, these defaults are likely to be sufficient.

Please see [action-figure-magic](https://github.com/damianmcdonald/action-figure-magic) in order to see a demo project that uses RestMagic. You will be able to see an example of how the static content for this project has been structured.

For use cases that are not covered by these defaults, a specifc path can be declared to reference the [static](https://github.com/damianmcdonald/rest-magic/tree/master/src/main/resources/static) directory.

Static content will be accessible using the name defined in `static.path.name`.

### static.index

`static.index` is the name of the initial page to be served from the [src/main/resources/static](https://github.com/damianmcdonald/rest-magic/tree/master/src/main/resources/static) when a user navigates to the root of your rest-magic application.

By default, the file to be served is `index.html`.

### stubs.root

`stubs.root` defines the path to the directory containing your data stubs.

In cases where this property is undefined, or the defined path does not exist, stubs will be served from the *convention* location of [src/main/resources/stubs](https://github.com/damianmcdonald/rest-magic/tree/master/src/main/resources/stubs).

**Note**: File stubs must be *UTF-8* encoded.

### upload.root

`upload.root` defines the path to the directory where binary file uploads are stored.

In cases where this property is undefined, or the defined path does not exist, binary file uploads will be stored in the *convention* location of [src/main/resources/uploads](https://github.com/damianmcdonald/rest-magic/tree/master/src/main/resources/uploads).

### downloads.root

`downloads.root` defines the path to the directory where binary file downloads are served.

In cases where this property is undefined, or the defined path does not exist, binary file dowloads will be served from the *convention* location of [src/main/resources/downloads](https://github.com/damianmcdonald/rest-magic/tree/master/src/main/resources/downloads).

### mockapi.package

On startup, RestMagic searches the default package `com.github.damianmcdonald.restmagic` for all class definitions that mixin the [RegistrableMock](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/system/RegistrableMock.scala) trait.

`mockapi.package` can be used to define an additonal package structure to be searched for all class definitions that mixin the [RegistrableMock](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/scala/com/github/damianmcdonald/restmagic/system/RegistrableMock.scala) trait.

The RestMagic demo project, [action-figure-magic](https://github.com/damianmcdonald/action-figure-magic), defines its mocked apis in a [different package](https://github.com/damianmcdonald/action-figure-magic/blob/master/src/main/resources/application.conf), using the `mockapi.package` property to define an additional package root to be searched.

---
Next step: [[Front End Development With RestMagic]]










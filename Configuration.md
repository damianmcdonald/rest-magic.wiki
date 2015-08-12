1. <a href="#app-conf">application.conf</a>
1. <a href="#problem">What Problem Does RestMagic Solve?</a>
1. <a href="#starting">Getting Started</a>

<a name="app-conf" />
## application.conf

Configuration of RestMagic takes place via [src/main/resources/application.conf](https://github.com/damianmcdonald/rest-magic/blob/master/src/main/resources/application.conf)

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

<a name="problem" />
## What Problem Does RestMagic Solve?

Modern web development typically uses frameworks and techniques that result in loose coupling between front-end and back-end services. 

This means that a data transfer format and structure is agreed upon (generally JSON) by the front and back ends. From the perspective of a front-end developer, a fully implemented back-end is not required for development purposes. All that is needed is a server that implements the expected endpoints and data structures.

This is where RestMagic enters the picture. The intention is that back-end services can be effectively and quickly mocked, allowing a front-end developer to concentrate on development tasks with the confidence of knowing that their code will continue to work when the RestMagic backend is replaced with a full back-end implementation.

To put this into a real world context, take a look at [action-figure-magic](https://github.com/damianmcdonald/action-figure-magic). This is a demo application that uses RestMagic to mock RESTful web services in order to create a fictitious website.

<a name="starting" />
## Getting Started

1. Git-clone this repository.

	```$ git clone git://github.com/damianmcdonald/rest-magic.git my-project```

2. Change directory into your clone:

	```$ cd my-project```

3. Launch SBT:

	```$ sbt```

4. Compile and test everything:

	```> test```

5. Start the application:

	```> re-start```

6. Start hacking on `src/main/scala/com/github/damianmcdonald/restmagic/MyMockApi.scala`

Learn more about [[Creating Your First Mock]] and [[Available Mocks]].








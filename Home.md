1. <a href="#what">What Is RestMagic?</a>
1. <a href="#problem">What Problem Does RestMagic Solve?</a>
1. <a href="#starting">Getting Started</a>

<a name="what" />
## What Is RestMagic?

It is an abstraction layer that sits above the Spray/AKKA frameworks and provides developers with the ability to declaratively create RESTful web service mocks.

It comes bundled with several pre-configured HTTP services that should cover most development needs.

The ubitquitous &ldquo;Hello World&rdquo; example is shown below to give you an initial feel of how RESTful web service mocks are declared.

```scala
private val helloWorldApi = SimpleRestConfig(
  httpMethod = GET,
  apiPath = "restmagic" / "helloworld",
  produces = `application/json`,
  dataMode = Inline(),
  responseData = """{ "response": "Hello World" }"""
)
```

This declaration results in a RESTful web service that:

* creates an endpoint at `/restmagic/helloworld`
* accepts `GET`requests
* responds with the MIME type; `application/json`
* responds with the literal value; `{ "response": "Hello World" }`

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

Next steps: [[Creating Your First Mock]]








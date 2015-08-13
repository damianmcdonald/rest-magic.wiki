## Anatomy Of A Mock

Let's jump straight into a complete code example in order to understand how to create API mocks in RestMagic.

Here is the complete class for a simple &ldquo;Hello World&rdquo; example.

```scala
package com.github.damianmcdonald.restmagic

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

  private val simpleRestApi = SimpleRestConfig(
    httpMethod = GET,
    apiPath = "restmagic" / "welcome",
    produces = `text/html`,
    dataMode = Inline(),
    responseData = """<h1>Hello World</h1>""",
    validate = true,
    displayName = "Simple Rest Api",
    displayUrl = "/restmagic/welcome"
  )
  
  override def getApiConfig = {
    List(
      simpleRestApi,
      parameterizedRestApi,
      parameterizedHttpByQueryStringApi
    )
  }
  
}
```

There are 3 points of interest in this class file to be examined.

1. Mixin traits `RegistrableMock` and `ConfiguratorUtils`

   To get started creating mocked web services, you need to create a class that mixes in the traits:
    * `com.github.damianmcdonald.restmagic.system.RegistrableMock`
    * `com.github.damianmcdonald.restmagic.configurators.utils.ConfiguratorUtils`

   rest-magic will search the package `com.github.damianmcdonald.restmagic` for any classes mixing in the `RegistrableMock` trait and will create web services for the definitions contained within those classes.  

   Optionally, if you have defined an alternate package via the `mockapi.package` property of `/src/main/resouces/application.conf`, then that package will also be searched for any classes mixing in the `RegistrableMock` trait and will create web services for the definitions contained within those classes.
   
2. Create the web service config declarations

   In this example we are creating a `SimpleRestConfig` declaration. 
   
   The `simpleRestApi` configuration will:
   
   * respond to http verb `GET` requests
   * listen for requests on the endpoint; protocol://hostname:port/restmagic/welcome
   * respond with a MIME type of `text/html`
   * respond with a value of `<h1>Hello World</h1>`
   
   See the [full catalogue of http service configuration](Http-Service-Config-Catalogue) declarations.
   
3. Implement the `getApiConfig` method

   The RegistrableMock trait requires the implementation of `getApiConfig`. This method returns a List containing all of the api configurations defined in this class to be transformed into web services.  
   
   **Don't forget** to add your service configuration objects to the List otherwise they will not be created!
   
Now that you know the basics about creating Web Service Mocks in RestMagic, you are ready to learn about the various [web service configuration types](Web-Service-Config-Catalogue) available that will allow you to create the mocked API that you require.

---
Next step: [[Configuration]]
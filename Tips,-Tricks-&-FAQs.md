1. <a href="#multi-params">Can ParameterizedRestConfig support multiple parameters?</a>

<a name="multi-params" />
## Can ParameterizedRestConfig support multiple parameters?

Strictly speaking, `ParameterizedRestConfig` is intended to support a *single* parameter only.

It is intended to be used with Url's of the format shown below:

```
GET http:/localhost:8085/mymagicapp/products/a12345

PUT http:/localhost:8085/mymagicapp/products/a12345
```

where the fictitious productId, _a12345_, is captured as a parameter given that is the segment that follows the final */* character. 

It is possible that you may have the use case where you need to support a Url that contains multiple parameters such as that shown below:

```
http:/localhost:8085/mymagicapp/products/{{category}}/{{item}}/{{itemId}}
```

In this use case you would need to capture the _category_, _item_ and _itemId_ parameters.

RestMagic can be _fudged_ to support this. An annotated, concrete implementation is shown below:

```scala
import com.github.damianmcdonald.restmagic.configurators._
import com.github.damianmcdonald.restmagic.configurators.DataMode._
import com.github.damianmcdonald.restmagic.configurators.ServeMode._
import com.github.damianmcdonald.restmagic.configurators.utils.ConfiguratorUtils
import com.github.damianmcdonald.restmagic.system.RegistrableMock
import spray.http.HttpMethods._
import spray.http.MediaTypes._
import spray.routing.Directives._

// (1) -- creates a case class that can be used for pattern matching
//        in our custom strategy function 
case class CategoryParams(category: String, item: String, itemId: String)

class MyMockApi extends RegistrableMock with ConfiguratorUtils {

 // (2) -- the custom strategy function that will be used to extract 
 //        and process the url parameters 
 val strategyFunc = (param: String, data: Map[String, String]) => {
   // by using the MATCH_ANY capture directive, we will recieve a 
   // String representation of the captured Url path.
   // given: http:/localhost:8085/mymagicapp/products/toys/lego/z54321
   // the captured Url path is: toys/lego/z54321
   
   // split on the "/" char to capture the individual url parameter segments
   val parts = param.split("/") // Array(toys, lego, z54321)
   
   // create our case class to be used in the pattern match
   val categoryParams = CategoryParams(parts(0), parts(1), parts(2))
   
   // logic to process the parameters and return the appropriate value
   // from the responseData Map (data)
   categoryParams match {
     case CategoryParams("toys", "actionfigures", _) => 
       data.getOrElse("1", throw new NoSuchElementException("key 1 not found"))
     case CategoryParams("toys", "lego", _) => 
       data.getOrElse("2", throw new NoSuchElementException("key 2 not found"))
     case CategoryParams("sports", _, "tennis") => 
       data.getOrElse("3", throw new NoSuchElementException("key 3 not found"))
   }
 }
  
  private val parameterizedRestApi = ParameterizedRestConfig(
    httpMethod = GET,
    // (3) -- use the MATCH_ANY directive to capture all the url parameters 
    apiPath = "restmagic" / "welcome" / MATCH_ANY, 
    produces = `application/json`,
    dataMode = FileStub(),
    responseData = Map(
      "1" -> "/toys/actionfigures/items.json",
      "2" -> "/toys/lego/items.json",
      "3" -> "/sports/raquets/tennis/items.json"
    ),
    // (4) -- use the CustomStrategy ServeModeType with our custom strategyFunc
    serveMode = CustomStrategy(strategyFunc),
    validate = true,
    displayName = "Parameterized Api that captures multiple parameters",
    displayUrl = "/mymagicapp/products/{{category}}/{{item}}/{{itemId}}"
  )

 
  override def getApiConfig = {
    List(
      parameterizedRestApi
    )
  }
  
}
```



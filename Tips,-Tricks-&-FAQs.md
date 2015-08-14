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

RestMagic can be _fudged_ to support this. Let's use a concrete example and then examine the process.

Our url format is: 

[http:/localhost:8085/mymagicapp/products/{{category}}/{{item}}/{{itemId}}](http:/localhost:8085/mymagicapp/products/{{category}}/{{item}}/{{itemId}})

Our `ParameterizedRestConfig` definition is:

```scala

```



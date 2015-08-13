1. <a href="#start-stop">Starting, Stopping And Hot Deploying</a>
1. <a href="#approaches">Front-End Development Approaches</a>

<a name="start-stop" />
## Starting, Stopping And Hot Deploying

You will not get very far in your RestMagic adventures if you don't know how to start and stop the application.

RestMagic uses [sbt](http://www.scala-sbt.org/) as its build tool along with the [sbt-revolver](https://github.com/spray/sbt-revolver) plugin which enables super-fast development turnaround for Scala applications.

It supports the following features:

* Starting and stopping your application in the background of your interactive SBT shell (in a forked JVM)
* Triggered restart: automatically restart your application as soon as some of its sources have been changed

### Start RestMagic

1) Browse to the root of your RestMagic project
```` 
$ cd my-rest-magic-project
```

2) Launch SBT:
```` 
$ sbt
```

3) Start RestMagic
```` 
> re-start
```

### Stop RestMagic

From the sbt console, stop RestMagic
```` 
> re-stop
```

### Hot deploy

The [sbt-revolver](https://github.com/spray/sbt-revolver) plugin supports hot deployments.

This means that when some of your source code changes, RestMagic will be automatically restarted so that you can see your latest changes in action.

From the sbt console, put RestMagic into hot deploy mode
```` 
> ~re-stop
```

<a name="approaches" />
## Front-End Development Approaches

RestMagic supports two different approaches to Front-End development.

* RestMagic as API provider only
* RestMagic as API provider and content server

### RestMagic as API provider only

The *RestMagic as API provider only* approach means that the static content assets of your Front-End (html, js, css, images etc.) are not hosted in or served by RestMagic.

Your Front-End assets could be running in a different web server or directly from the file system.

RestMagic supports CORS (Cross-origin resource sharing), which means that your resource requests do not have to come from the same origin.

Just bear in mind that some browsers enforce the *same-origin policy*, overriding the behaviour of RestMagic.

In these cases you will need to configure your browser in such a way as to allow CORS requests.

Nick Raboy's [blog post](https://blog.nraboy.com/2014/08/bypass-cors-errors-testing-apis-locally/) gives some pointers for enabling CORS support in various browsers.

The [Using CORS tutorial](http://www.html5rocks.com/en/tutorials/cors/) by the guys over at *html5rocks* is also a good read to bring you up to speed with CORS.

### RestMagic as API provider and content server

The *RestMagic as API provider and content server* approach means that the static content assets of your Front-End (html, js, css, images etc.) are hosted by RestMagic.

Please see the [[Configuration]] page for details on the conventions used by RestMagic for static content.

The [action-figure-magic](https://github.com/damianmcdonald/action-figure-magic) demo project uses the *RestMagic as API provider and content server* approach and demonstrates how content should be structured and layed out when using this approach.

---
Next step: [[Htp Service Configuraton Catalogue]]



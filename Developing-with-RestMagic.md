1. <a href="#start-stop">Starting, stopping and hot deploying</a>
1. <a href="#declaration">Declaring a ParameterizedRestErrorConfig</a>
1. <a href="#parameters">API Parameters</a>

<a name="start-stop" />
## Starting, stopping and hot deploying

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





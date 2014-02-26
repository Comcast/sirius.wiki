####Frameworks / Languages Used

* Scala 2.10 - http://www.scala-lang.org/  
* Akka 2.2.1 - http://akka.io/  
* Java 1.6 - http://www.oracle.com/technetwork/java  

####Building Sirius

You can build and install Sirius with maven:
```
mvn clean install
```

Or sbt:
```
sbt package
```

To build [[waltool]], run
```
sbt make-standalone
```

After running `make-standalone`, [[waltool]] is available at `target/sirius-standalone/bin/waltool`

####Contributing

Please refer to our [Contributing Guildelines](/Comcast/sirius/blob/master/CONTRIBUTING.md) page.
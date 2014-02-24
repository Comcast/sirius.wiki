======

The tutorial below uses modified code snippets from our [reference applications](../../sirius-reference-app) which implement simple distributed and consistent data stores using the Sirius library. We will first walk through the steps to write a Sirius powered application.

When developing with Sirius there are four blocks that you need. A Sirius representation, some class
that configures what will be your Sirius Implementation. A RequestHandler class that extends the Sirius
RequestHandle trait/interface, overriding the handleGet, handlePut and handleDelete method. A controller
class that determines when and what data gets written to or read from Sirius. And finally a implementation
of some in memory data store.

Configuring Sirius: Here we configure what the cluster will look like, how many, how often they message
each other etc.
    ```java
    public SiriusImpl initializeSirius(RequestHandler requestHandler,
    		String siriusLog, String clusterConfig, int siriusPort){
    ```

####Implementing a RequestHandler with a Simple Backend

The [RequestHandler](../blob/master/src/main/scala/com/comcast/xfinity/sirius/api/RequestHandler.scala)
has three methods to implement:

- *handleGet(String key)* - retrieves data from the backend
- *handlePut(String key, byte[] body)* - updates or creates an item
- *handleDelete(String key)* - deletes an item

A complex Sirius application will probably have the backend logic separated into a separate classes, but to keep this example simple our [RequestHandler](../blob/master/src/main/scala/com/comcast/xfinity/sirius/api/RequestHandler.scala) will use a [ConcurrentHashMap](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ConcurrentHashMap.html) as the backend implementation.  The [groovy reference application](https://github.com/Comcast/sirius-reference-app/blob/master/groovy/siriusShell.groovy#L142) demonstrates this type of implementation

``` groovy
public class DefaultRequestHandler implements RequestHandler {
    private static final String OK = "ok"

    ConcurrentHashMap backend = [:]

    @Override
    public SiriusResult handleGet(String key) {
        String value = backend.get(key)

        if (value == null) {
            println "[$key] does not have a value"
            return SiriusResult.none()
        }

        println "value for [$key] is [$value]"
        return SiriusResult.some(value)
    }

    @Override
    public SiriusResult handlePut(String key, byte[] body) {
        def value = new String(body)
        backend.put(key, value)

        println "added value [$value] to backend with key [$key]"
        return SiriusResult.some(OK)
    }

    @Override
    public SiriusResult handleDelete(String key) {
        def value = backend.remove(key)

        if (value) {
            println "deleted value [$value] for [$key]"
        } else {
            println "key [$key] does not exist"
        }

        return SiriusResult.some(OK)
    }

}
```

The [RequestHandler](../blob/master/src/main/scala/com/comcast/xfinity/sirius/api/RequestHandler.scala) implementation not used directly, but instead it is inserted into Sirius's workflow for updating and retrieving data.   

Here we are only interested in the handlePut and handleGet. When you
issue an enqueuePut the underlying Sirius library also fires the corresponding RequestHandler’s handlePut
method. when you issue an enqueueGet the Sirius library then fires the corresponding RequestHandler’s
handleGet method.
   ```java
    public SiriusResult handleGet(String key)
    	map.get(key)
    public SiriusResult handlePut(String key, byte[] data)
    	map.put(key,data)
    public SiriusResult handleDelete(String key)
    	map.remove(key)



    public SiriusResult handlePut(String key, byte[] body){
        logger.trace("Handling a PUT {}-size:{}", key, body);

        Container container = Container.deserialize(body);
        InMemoryDataStore.IMS.createContainer(container);
        if(container != null){
           return SiriusResult.some(OK);
        }
        else{
            return SiriusResult.none();
        }

    }

    public SiriusResult handleDelete(String key){......}
   ```

Storing Data in Sirius: Storing data in Sirius is simple. You can do an enqueueGet, enqueuePut or enqueueDelete.
    ```java
    Future <SiriusResult> future = sirius.enqueuePut(key, bytes)
    Future <SiriusResult> future = sirius.enqueueGet(key)
    ```

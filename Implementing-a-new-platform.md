# Prerequisites
To use a new type of crowdworking platform with CrowdControl, the platform needs to provide the following features:
- An API to create and delete a task
- Possibility to embed HTML in the task (i.e. present custom HTML to the worker)

# Implementation
The implementation is divided into backend and frontend.
In the backend you have to implement one Java interface and for the frontend you need to write
HTML and/or javascript to embed the [worker-ui](https://github.com/coolcrowd/worker-ui) library.


## Backend
The interface that defines a platform in the object-service is defined in
[`Platform`](https://github.com/coolcrowd/object-service/tree/master/src/main/java/edu/kit/ipd/crowdcontrol/objectservice/crowdworking/Platform.java)
which belongs to the `crowdworking` package. Be sure to read the contained **javadoc** for information that is not covered here.

1. The most important method is `CompletableFuture<JsonElement> publishTask(Experiment experiment)`.
   You get an experiment from the parameters and can publish all the needed data on the platform.
   The return type might look a bit confusing as it is a `JsonElement` but this comes in useful if you
   need to store more than one value to identify your task later. However, it is sufficient to return a JSON like
   ```json
   {
    "identification": "platformSpecificTaskId"
   }
   ```
   The returned value will be used to identify the published task internally.

2. The second most important method is `CompletableFuture<Boolean> unpublishTask(JsonElement data)`.
   You get the previously returned value of `publishTask()` as parameter.
   Use this `JsonElement` to remove the task from the platform.

3. To let a worker participate in an experiment we need to be able to distinguish and identify him.
   Therefore, a platform should identify a worker based on *URL query parameters*.
   These parameters are specified in the frontend implementation and are under your control.
   So it might be enough to just pass an *ID* specific to the platform.
   However, it is possible to just return and empty optional. Then the fallback worker will be used with a simple
   email as identification.
   ```java
   Optional<WorkerIdentificationComputation> getWorker() {
       return Optional.empty();
   };
   ```

4. If the platform you want to use has its own payment service you would need to implement the [`Payment` interface](https://github.com/coolcrowd/object-service/blob/master/src/main/java/edu/kit/ipd/crowdcontrol/objectservice/crowdworking/Payment.java).
   You can look at how it's done in the [Mturk implementation](https://github.com/coolcrowd/object-service/tree/master/src/main/java/edu/kit/ipd/crowdcontrol/objectservice/crowdworking/mturk).
   If your desired platform does not provide any payment service you can use the payment provided by CrowdControl that utilizes amazon gift cards.  Just return an empty optional.

5. The missing methods of the Platform interface should be self explaining.
   See [`LocalPlatform`](https://github.com/coolcrowd/object-service/blob/master/src/main/java/edu/kit/ipd/crowdcontrol/objectservice/crowdworking/local/LocalPlatform.java)
   for a simple example implementation.

6. To setup and configure the new platform, you can use some predefined properties from the configuration file.

## Frontend

To implement the frontend refer to the [these html files](https://github.com/coolcrowd/worker-ui/tree/master/src).
`index.html` serves as the frontend for the *local platform*. `sample.html` has a rather minimal usage of the library.

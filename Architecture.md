Overview
--------

[[images/architecture.png]]

CrowdControl is divided in five different services:
* [database](https://github.com/coolcrowd/object-service)
* [object-service](https://github.com/coolcrowd/object-service)
* [worker-service](https://github.com/coolcrowd/worker-service)
* [worker-ui](https://github.com/coolcrowd/worker-ui)
* [control-ui](https://github.com/coolcrowd/control-ui)

The **object-service** is the central backend, responsible for managing requests from the worker-service and the control-ui, loading and storing data from/into the database, and evaluating answers and ratings.

The **worker-service** is CrowdContol's public interface used to establish communication between the backend and the worker-ui.

Both the **control-ui** and the **worker-ui** are frontends, serving as an interface respectively to the operator or the workers.
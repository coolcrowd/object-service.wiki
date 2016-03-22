Overview
--------

[[images/architecture.png]]

CrowdControl is devided in five different services:
* [object-service](https://github.com/coolcrowd/object-service)
* [database](https://github.com/coolcrowd/object-service)
* [worker-service](https://github.com/coolcrowd/worker-service)
* [worker-ui](https://github.com/coolcrowd/worker-ui)
* [control-ui](https://github.com/coolcrowd/control-ui)

The **object-service** is the central backend, responsible for managing requests from the worker-service and the control UI, storing and loading data into/from the database, and evaluating answers and ratings.

The **worker-service** is CrowdContol's public interface used to establish communication between the backend and the worker UI

Both the **control UI** and the **worker UI** are frontends, serving as an interface respectively to the operator or the workers
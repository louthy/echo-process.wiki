The power of any actor system, especially when it comes to a changing network topology is in its message routing and dispatching. The Echo.Process system has a number of mechanisms for dealing with this:

Mechanism | Description
----------|------------
[Tell](https://github.com/louthy/echo-process/wiki/Tell) | Send a message to a `Process` - This should be your preferred mechanism for communicating with processes
[Ask](https://github.com/louthy/echo-process/wiki/Ask) | Request/response for processes - use this sparingly.
[ProcessId](https://github.com/louthy/echo-process/wiki/ProcessId) | Holds a Process location address
[Routers](https://github.com/louthy/echo-process/wiki/Routers) | A router is a `Process`  that manage sets of 'worker' processes by routing the received messages, following pre-defined behaviours, e.g. Round-robin, broadcast, etc.
[Dispatchers](https://github.com/louthy/echo-process/wiki/Dispatchers) | Similar to routers but without the need for a router process, all routing is done by the sender
[Registered processes](https://github.com/louthy/echo-process/wiki/Registered-processes) | A sort of DNS for Processes, can also register dispatchers
[Roles](https://github.com/louthy/echo-process/wiki/Roles) | A special type of dispatcher that's aware of the aliveness of cluster nodes and what their roles are

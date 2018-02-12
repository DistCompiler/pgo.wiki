### Abstract

This describes the protocol used by a distributed PlusCal algorithm compiled by PGo. Before processes can start executing their algorithms, they need to agree whether global state has been properly initialized and to establish connections with one another. In this protocol, a process is arbitrarily chosen to play the role of **coordinator** and the other processes get information about node locations from it.

### The Protocol

![initialization_protocol](https://user-images.githubusercontent.com/613784/36078330-7a1e2944-0f29-11e8-8bff-86ac5960e1fd.png)

#### DIAL

When processes are created, they attempt to send a `DIAL` message to the coordinator (determined at compile-time). In case that fails, processes keep trying to contact the process coordinator until it finally succeeds (in the example above, P<sub>1</sub> is started before P<sub>2</sub>). The coordinator acknowledges `DIAL` messages, and processes then wait for a message from the coordinator.

#### { P<sub>1</sub>, ..., P<sub>n</sub> }

As soon as the coordinator receives `DIAL` messages from every process, it sends each process a list of IP:port addresses where each other process in listening on. These addresses can be used to communicate across processes.

#### CONNECTED

When a process receives the list of other processes in the system, it establishes a connection with them. When that is completed, a `CONNECTED` message is sent to the coordinator to indicate that that process is ready to start any time.

#### START

When the coordinator received `CONNECTED` messages from every other process, it is then responsible for starting the actual execution of the algorithms specified in PlusCal. The coordinator sends a `START` message to every process, indicating that it can now start algorithm execution.

### Implementation Considerations

* Communication will probably happen over Go RPC, which runs on top of TCP.
* Failures are not handled
* In the initial implementation of this protocol, determining which process is coordinator can be done by the PGo compiler and hardcoded into the generated Go source.
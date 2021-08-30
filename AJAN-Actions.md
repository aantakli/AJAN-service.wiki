As described in chapter [SPARQL BT Leaf Nodes] (https://github.com/aantakli/AJAN-service/wiki/SPARQL-BT-Leaf-Nodes), AJAN actions are 'external' HTTP-based services or 'internal' plugin-based methods that can be executed by an AJAN agent via an SBT action node. Such a node uses an *Action Definition* to communicate with such a method. An *Action Definition* specifies not only how a client can communicate with such a method, but also how an action or method transforms the agent's domain and what input data is required to execute such a method. The input for action execution is defined by the 'bt:inputs' field of the SBT node and evaluated based on the selected *action definition*. *Action definitions* are stored in the services repository (e.g. http://localhost:8090/rdf4j/repositories/services) of an AJAN instance and can be added dynamically during agent execution. A use case for this could be an agent querying an external HTTP service via HTTP/GET to obtain its *Action Definition* in order to subsequently use that service.

The general parts of an *Action Definition* are:

* Communication
* Transformation
* Binding

**Communication:** An action or method can respond synchronously or asynchronously. In the first case, this means that the agent can expect a response from an action immediately after it has been executed. In the second case, the agent may have to wait for an undefined time until an action is completed and thus its result is received. An example could be a navigation action of an avatar in a simulation environment. This action is subject to geometric constraints, so the duration of this action is variable and the action itself is asynchronous. Asynchronous actions can be aborted and the respective SBT action node has a RUNNING state which is not the case for synchronous actions.

**Transformation:** 

**Binding:**




Each test structure is simple: Peers send messages. Other peers are expected to receive messages. Messages are supposed to be transmitted when they are sent before or during an encounter. Encounter can be stopped and re-established. Basis of an encounter is either a direct connection between two peer or a hub mediated connection. 

Messages can be short, longer or even huge - we have to define what that really means in terms of number of bytes.

From that perspective, it is easy. We need building blocks for testing for
* Connection establishment (direct, hub mediated)
* Sequence of connect/send/disconnnect/ operations in any reasonable variant
* checking for the expected result

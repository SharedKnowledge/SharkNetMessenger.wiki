Each test structure is simple: Peers send messages. Other peers are expected to receive messages. Messages are supposed to be transmitted when they are sent before or during an encounter. Encounter can be stopped and re-established. Basis of an encounter is either a direct connection between two peer or a hub mediated connection. 

Messages can be short, longer or even huge - we have to define what that really means in terms of number of bytes.

We need to test if any reasonable variant of connecting, sending, disconnnecting works.

We can even name it like this: CSD or more specific Cab;Sa:1;Dab;Eb:1 which is to be read as: a connects to b, a sends message 1, a disconnects from B, we expect B to receive message 1.

Or even more complex:
Cab;Sa:1;Dab;Sa2;Eb:1,!2
Same scenario but a sends another message 2 that is not expected to be received by b. That scenario language is used as input for our test generator but also as shorthand for insiders.

We need building blocks to test
* Connection establishment (direct, hub mediated)
* Checking for the expected result

We need a well defined set of test sequences. That test set defines what to expect from a certain version of our software.

We use the word **basic** to label the following test scenarios.

Two peers exchange a single message in variants.

| Scenario | #bytes | Action Sequence | Expected Result | shorthand | Scripts | Tests |
| -------- | -------| --------------- | --------------- | --------- | ------- | ----- |
|CSx (fkna: CoreA)| <100 | B opens port; A connects to B; A sends message | B received message | Cab;Sa:1;Eb:1 | [v1](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreA1/v1/) | [plan&results](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreA1/TestsOverview.ods) |
|SCx (fkna: CoreA)| <100 | A sends message; B opens port; A connects B | B received message | Sa:1;Cab;Eb:1 | [v1](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreB1/v1/) | [plan&results](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreB1/TestsOverview.ods) |

In a real test, x must be replace by a message len. Default is 1: A single byte is sent during a CS test.
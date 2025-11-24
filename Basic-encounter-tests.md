Two peers exchange a single message in variants.

| Scenario | #bytes | Action Sequence | Expected Result | shorthand | Scripts | Tests |
| -------- | -------| --------------- | --------------- | --------- | ------- | ----- |
|CoreA1 | <100 | B opens port; A connects to B; A sends message | B received message | | [v1](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreA1/v1/) | [plan&results](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreA1/TestsOverview.ods) |
|CoreA2 | <100 | A opens port; B connects to A; B sends message | A received message | | [v1](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreA2/v1/) | [plan&results](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreA2/TestsOverview.ods) |
|CoreB1 | <100 | A sends message; B opens port; A connects B | B received message | | [v1](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreB1/v1/) | [plan&results](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreB1/TestsOverview.ods) |
|CoreB2 | <100 |B sends message; A opens port; B connects to A | A received message | | [v1](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreB2/v1/)| [plan&results](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreB2/TestsOverview.ods) |

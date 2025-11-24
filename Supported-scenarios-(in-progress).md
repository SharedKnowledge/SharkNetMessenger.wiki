page is heavily under construction... 

### TCP Chain - Combined Scenarios
## Hub
### Prerequisite
| Scenario #| Peer Count | Message | Action Sequence | Expected Result | Commands |
| --------- | ---------- | --------| --------------- | --------------- | ------------- |
|Hub_Host|1|-|Peer 0 (Host) starts the hub in a separate process|The hub is ready for connections.| startHub 6907 <br> wait 60000  <br> stopHub 6907 <br> exit|
### Core Scenarios
| Scenario #| Peer Count | Message | Action Sequence | Expected Result | PeerA | PeerB |
| --------- | ---------- | --------| --------------- | --------------- | ------|------ |
|Hub_Core1| 2 | - | -hubHost <br> - Peer A connects to the Hub <br> - Peer B connects to the Hub. | Peer A and Peer B have an encounter through the Hub.| wait 2000 <br> connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>lsMessages<br>exit| wait 500<br>wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 500<br>lsMessages<br>exit|
|Hub_Core2| 2 | - | -hubHost <br> - Peer B connects to the Hub <br> - Peer A connects to the Hub. | Peer A and Peer B have an encounter through the Hub.| wait 500<br>wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 500<br>lsMessages<br>exit| wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>lsMessages<br>exit|
| Hub_A1| 2 | char | [Hub_Host](#Hub#Prerequisite), Hub_Core1, Peer A sends a message | Peer B receives the message.| wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>sendMessage HUBCoreA1_ sn/characters<br>wait 5000<br>lsMessages<br>exit| wait 500<br>wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 500<br>wait 5000<br>lsMessages<br>exit|
| Hub_A2    |   2   |char| [Hub_Host](#Hub#Prerequisite), Hub_Core2, Peer B sends a message | Peer A receives the message.| wait 500<br>wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 500<br>sendMessage HUBCoreA2_ sn/characters<br>wait 5000<br>lsMessages<br>exit| wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 5000<br>lsMessages<br>exit|
| Hub_B1    |   2        |char| [Hub_Host](#Hub#Prerequisite), Peer A sends a message, Hub_Core1 | Peer B receives the message. |sendMessage HUBCoreB1_ sn/characters<br>wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 6000<br>lsMessages<br>exit| wait 500<br>wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 500<br>wait 6000<br>lsMessages<br>exit|
| Hub_B2    |   2        |char| [Hub_Host](#Hub#Prerequisite), Peer B sends a message, Hub_Core2 | Peer A receives the message. |sendMessage HUBCoreB2_ sn/characters<br>wait 500<br>wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 500<br>wait 6000<br>lsMessages<br>exit | wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 6000<br>lsMessages<br>exit|

### Combined Scenarios
| Scenario #| Peer Count | Message | Action Sequence | Expected Result |PeerA| PeerB|
| --------- | ---------- | --------| --------------- | --------------- | -----|---- |
|Hub_DisA1 |     2        |char| [Hub_Host](#Hub#Core-Scenarios), [Hub_Core1](#Hub#Core_Scenarios), Peer B disconnects from the hub, Peer A sends a message. | Peer B receives the message. |wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 6000<br>sendMessage HUBCoreA1_Dis_ sn/characters<br>wait 24000<br>wait 5000<br>lsMessages<br>exit | wait 500<br>wait 2000<br>connectHub <br>localhost 6907<br>wait 2000<br>wait 1000y<br>lsEncounter<br>wait 500<br>disconnectHub 1<br>wait 24000<br>wait 5000<br>lsMessages<br>exit|
|Hub_DisB1 |     2        |char| [Hub_Host](#Hub#Core-Scenarios), [Hub_Core2](#Hub#Core-Scenarios), Peer A disconnects from the hub, Peer B sends a message. | Peer A receives the message. | wait 500<br>wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 500<br>disconnectHub 1<br>wait 12000<br>wait 6000<br>lsMessages<br>exit|wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 6000<br>sendMessage HUBCoreB1_Dis_ sn/characters<br>wait 6000<br>lsMessages<br>exit|
|Hub_DisA2 |     2        |char| [Hub_Host](#Hub#Core-Scenarios), [Hub_Core1](#Hub#Core-Scenarios), Peer B disconnects from the hub, Peer B sends a message. | Peer A receives the message. |wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 6000<br>wait 5000<br>lsMessages<br>exit | wait 500<br>wait 2000<br>connectHub localhost 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 500<br>disconnectHub 1<br>wait 12000<br>sendMessage HUBCoreA2_Dis_ sn/characters<br>wait 5000<br>lsMessages<br>exit|
|Hub_DisB2 |     2        |char| [Hub_Host](#Hub#Core-Scenarios), [Hub_Core2](#Hub#Core-Scenarios), Peer A disconnects from the hub, Peer A sends a message. | Peer B receives the message.  |wait 2000<br>connectHub FILLER_IP 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 6000<br>disconnectHub 1<br>wait 3000<br>sendMessage HUBCoreB2_Dis sn/characters<br>wait 5000<br>lsMessages<br>exit|wait 500<br>wait 2000<br>connectHub FILLER_IP 6907<br>wait 2000<br>wait 1000<br>lsEncounter<br>wait 500<br>disconnectHub 1<br>wait 12000<br>wait 5000<br>lsMessages<br>exit|

# Test Runs
## 9.11.2025
12 tests passed, 6 tests failed. (Test protocol txt format incompatible... couldn't include. //todo)
Files here: [test files](https://github.com/SharedKnowledge/SharkNetMessenger/tree/master/src/asapEngineTestSuite/testRuns)
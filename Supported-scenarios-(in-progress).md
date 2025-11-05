# Introduction
This is a list of core and combined scenarios for the automated distributed testing of SharkNetMessenger. 

## TCP Chain

### Core Scenarios
| Scenario #| Peer Count | Message | Action Sequence | Expected Result | PeerA | PeerB |
| --------- | ---------- | --------| --------------- | --------------- | ------------- | ---- |
|CoreA1 | 2 | char / file | - Peer B opens a TCP port <br> - Peer A connects to Peer B on this port <br> - Peer A sends a message | Peer B receives the message | wait 6000 <br> connectTCP FILLER_IP 4444 <br> wait 6000 <br> sendMessage TCPChain_CoreA1 sn/characters <br> wait 5000 <br> lsMessages <br> exit| openTCP 4444 <br> wait 36000 <br> wait 5000 <br> lsMessages <br> exit|
|CoreA2 | 2 | char / file | - Peer A opens a TCP port <br> - Peer B connects to Peer A on this port <br> - Peer B sends a message | Peer A receives the message | openTCP 4444 <br> wait 36000 <br> wait 5000 <br> lsMessages <br> exit| wait 6000 <br> connectTCP FILLER_IP 4444 <br> wait 6000 <br> sendMessage TCPChain_CoreA2 sn/characters <br> wait 5000 <br> lsMessages <br> exit|
|CoreB1 | 2 | char / file |- Peer A sends a message <br> - Peer B opens a TCP port <br> - Peer A connects to Peer B through this port <br> | Peer B receives the message |wait 2000 <br> sendMessage TCPChain_CoreB1 sn/characters <br> wait 6000 <br> connectTCP FILLER_IP 4444 <br> lsMessages <br> exit | openTCP 4444 <br> wait 36000 <br> lsMessages <br> exit |
|CoreB2 | 2 | char / file |- Peer B sends a message <br> - Peer A opens a TCP port <br> - Peer B connects to Peer A through this port <br> | Peer A receives the message | openTCP 4444 <br> wait 36000 <br> wait 5000 <br> lsMessages <br> exit| wait 2000 <br> sendMessage TCPChain_CoreB2 sn/characters <br> wait 6000 <br> connectTCP FILLER_IP 4444 <br> wait 5000 <br> lsMessages <br> exit |

### Combined Scenarios
The action sequences of the integrated core scenarios will be referred to by the names of the scenarios.
| Scenario #| Peer Count | Message | Action Sequence | Expected Result | PeerA | PeerB |
| --------- | ---------- | --------| --------------- | --------------- | ------|------ |
|CoreA1_Dis | 2 | char/file | [Core_A1](#TCP_Chain#Core_Scenarios), <br> A disconnects from B,  [Core_A1](#Core_Scenarios). | B receives the message. | wait 6000 <br> connectTCP localhost 4444 <br> wait 6000 <br> sendMessage TCPChain_CoreA1 sn/characters <br> closeEncounter 1 <br> wait 3000 <br> wait 6000 <br> connectTCP localhost 4444 <br> wait 6000 <br> sendMessage TCPChain_CoreA1 sn/characters <br> wait 5000 <br> lsMessages <br> exit|openTCP 4444 <br> wait 36000 <br> wait 5000 <br> lsMessages <br> exit|
|CoreA2-Dis | 2 | char/file |  [Core_A2](#TCP_Chain#Core_Scenarios), <br> B disconnects from A,  [Core_A2](#Core_Scenarios). | A receives the message. |
|CoreB1-Dis | 2 | char / file | [Core_B1](#TCP_Chain#Core_Scenarios), <br> A disconnects from B, [Core_B1](#Core_Scenarios). | B receives the message. |
|CoreB2-Dis | 2 | char / file | [Core_B2](#TCP_Chain#Core_Scenarios), <br> B disconnects from A, [Core_B2](#Core_Scenarios). | A receives the message.|
tbc

## Additional Combinations
|           | A <-> B    | B <-> C    | Result | Environment |
| --------- | ---------- | ---------- | --- | --- |
| **TC001** | CoreA1     | CoreA1     |
| **TC002** | CoreA1     | CoreA2     |
| **TC003** | CoreA2     | CoreA1     |
| **TC004** | CoreA2     | CoreA2     |
| **TC005** | CoreA1     | CoreB1     |
| **TC006** | CoreA1     | CoreB2     |
| **TC007** | CoreA2     | CoreB1     |
| **TC008** | CoreA2     | CoreB2     |
| **TC009** | CoreB1     | CoreA1     |
| **TC010** | CoreB1     | CoreA2     |
| **TC011** | CoreB2     | CoreA1     |
| **TC012** | CoreB2     | CoreA2     |
| **TC013** | CoreB1     | CoreB1     |
| **TC014** | CoreB1     | CoreB2     |
| **TC015** | CoreB2     | CoreB1     |
| **TC016** | CoreB2     | CoreB2     |
| **TC017** | CoreA1     | CoreA1_Dis |
| **TC018** | CoreA1     | CoreA2_Dis |
| **TC019** | CoreA1     | CoreB1_Dis |
| **TC020** | CoreA1     | CoreB2_Dis |
| **TC021** | CoreA2     | CoreA1_Dis |
| **TC022** | CoreA2     | CoreA2_Dis |
| **TC023** | CoreA2     | CoreB1_Dis |
| **TC024** | CoreA2     | CoreB2_Dis |
| **TC025** | CoreA1_Dis | CoreA1     |
| **TC026** | CoreA1_Dis | CoreA2     |
| **TC027** | CoreA1_Dis | CoreB1     |
| **TC028** | CoreA1_Dis | CoreB2     |
| **TC029** | CoreA2_Dis | CoreA1     |
| **TC030** | CoreA2_Dis | CoreA2     |
| **TC031** | CoreA2_Dis | CoreB1     |
| **TC032** | CoreA2_Dis | CoreB2     |
| **TC033** | CoreA1_Dis | CoreA1_Dis |
| **TC034** | CoreA1_Dis | CoreA2_Dis |
| **TC035** | CoreA1_Dis | CoreB1_Dis |
| **TC036** | CoreA1_Dis | CoreB2_Dis |
| **TC037** | CoreA2_Dis | CoreA1_Dis |
| **TC038** | CoreA2_Dis | CoreA2_Dis |
| **TC039** | CoreA2_Dis | CoreB1_Dis |
| **TC040** | CoreA2_Dis | CoreB2_Dis |

## Hub
### Prerequisite
| Scenario #| Peer Count | Message | Action Sequence | Expected Result | Actual Result |
| --------- | ---------- | --------| --------------- | --------------- | ------------- |
|Hub_Host|1|-|Peer 0 (Host) starts the hub in a separate process|The hub is ready for use.|-|
### Core Scenarios
| Scenario #| Peer Count | Message | Action Sequence | Expected Result | Actual Result |
| --------- | ---------- | --------| --------------- | --------------- | ------------- |
|Hub_Core1| 2 | - | -hubHost <br> - Peer A connects to the Hub <br> - Peer B connects to the Hub. | Peer A and Peer B have an encounter through the Hub.|
|Hub_Core2| 2 | - | -hubHost <br> - Peer B connects to the Hub <br> - Peer A connects to the Hub. | Peer A and Peer B have an encounter through the Hub.|
| Hub_A1    |   2        |char/file| [Hub_Host](#Hub#Prerequisite), Hub_Core1, Peer A sends a message | Peer B receives the message.| |
| Hub_A2    |   2        |char/file| [Hub_Host](#Hub#Prerequisite), Hub_Core2, Peer B sends a message | Peer A receives the message.| |
| Hub_B1    |   2        |char/file| [Hub_Host](#Hub#Prerequisite), Peer A sends a message, Hub_Core1 | Peer B receives the message. | |
| Hub_B2    |   2        |char/file| [Hub_Host](#Hub#Prerequisite), Peer B sends a message, Hub_Core2 | Peer A receives the message. | |

### Combined Scenarios
| Scenario #| Peer Count | Message | Action Sequence | Expected Result | Actual Result |
| --------- | ---------- | --------| --------------- | --------------- | ------------- |
|Hub_DisA1 |     2        |char/file| [Hub_Host](#Hub#Core-Scenarios), [Hub_Core1](#Hub#Core_Scenarios), Peer B disconnects from the hub, Peer A sends a message. | Peer B receives the message. | |
|Hub_DisB |     2        |char/file| [Hub_Host](#Hub#Core-Scenarios), [Hub_Core2](#Hub#Core-Scenarios), Peer A disconnects from the hub, Peer B sends a message. | Peer A receives the message. | | 
|Hub_DisA2 |     2        |char/file| [Hub_Host](#Hub#Core-Scenarios), [Hub_Core1](#Hub#Core-Scenarios), Peer B disconnects from the hub, Peer B sends a message. | Peer A receives the message. | |
|Hub_DisB_Rev |     2        |char/file| [Hub_Host](#Hub#Core-Scenarios), [Hub_Core2](#Hub#Core-Scenarios), Peer A disconnects from the hub, Peer A sends a message. | Peer B receives the message.  |


# Test Run 24.10.2025
| Test ID      | Test Environment (OS / Version / Config)     | Expected Output        | Actual Output          | Result (Pass/Fail) | Comments                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------ | -------------------------------------------- | ---------------------- | ---------------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HubCore1     | macOS Ventura Version 13.7.8 (22H730), local | Encounter              | Encounter              | Pass               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| HubCore2     | macOS Ventura Version 13.7.8 (22H730), local | Encounter              | Encounter              | Pass               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| HubA1        | macOS Ventura Version 13.7.8 (22H730), local | Message received       | Message received       | Pass               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| HubDis_A1    | macOS Ventura Version 13.7.8 (22H730), local | Message received       | Message received       | fail               | Message sent before disconnecting. Faulty command list (//todo)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| HubA2        | macOS Ventura Version 13.7.8 (22H730), local | Message received       | Message received       | pass               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| HubDis_A2    | macOS Ventura Version 13.7.8 (22H730), local | Message received       | Message received       | fail               | Message sent before disconnecting. Faulty command list (//todo)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| HubB1        | macOS Ventura Version 13.7.8 (22H730), local | Message received       | Message received       | pass               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| HubDis_B1    | macOS Ventura Version 13.7.8 (22H730), local | Message received       | Message received       | fail               | Message sent before disconnecting. Faulty command list (//todo)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| HubB2        | macOS Ventura Version 13.7.8 (22H730), local | Message received       | Message received       | pass               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| HubDis_B2    | macOS Ventura Version 13.7.8 (22H730), local | Message received       | Message received       | fail               | Message sent before disconnecting. Faulty command list (//todo)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------ | -------------------------------------------- |                        |                        |                    |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| CoreA1       | macOS Ventura Version 13.7.8 (22H730), local | Message received       | Message received       | pass               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| CoreA1_Dis   | macOS Ventura Version 13.7.8 (22H730), local | Both messages received | Both messages received | pass               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| CoreA2       | macOS Ventura Version 13.7.8 (22H730), local | Message received       | Message received       | pass               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| CoreA2-Dis   | macOS Ventura Version 13.7.8 (22H730), local | Both messages received | No message receieved   | fail               | Command list faulty. Null Pointer Exception:<br>```Exception in thread "Thread-10" java.lang.NullPointerException: Cannot invoke "java.util.List.isEmpty()" because "messageList" is null<br>	at net.sharksystem.asap.engine.ASAPOnlineMessageSenderEngineSide.sendStoredMessages(ASAPOnlineMessageSenderEngineSide.java:132)<br>	at net.sharksystem.asap.protocol.ASAPSessionImpl.sendOnlineMessages(ASAPSessionImpl.java:171)<br>	at net.sharksystem.asap.protocol.ASAPSessionImpl.access$200(ASAPSessionImpl.java:17)<br>	at net.sharksystem.asap.protocol.ASAPSessionImpl$OnlineMessageSenderThread.run(ASAPSessionImpl.java:182)``` |
| CoreB1       | macOS Ventura Version 13.7.8 (22H730), local | Message received       | No Message received    | fail               | Timing issue. A terminates early. (//todo)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| CoreB1-Dis   | macOS Ventura Version 13.7.8 (22H730), local | Both messages received | No message received    | fail               | First message sent correctly, second one before disconnecting. However none of them are delivered.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| CoreB2       | macOS Ventura Version 13.7.8 (22H730), local | Message received       | Message received       | pass               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| CoreB2-Dis   | macOS Ventura Version 13.7.8 (22H730), local | Both messages received | No Message received    | fail               | First message was sent at the right time, (maybe too close to disconnection... hub needs longer with everything), second one just before disconnecting (mere milliseconds) None of the messages were delivered. (//todo)                                                                                                                                                                                                                                                                                                                                                                                                                 |


The required shell scripts needed to run the script generator are available here: (local testing, distributed testing is in the making)
https://github.com/cemreozen/sharkNetMessengerCoreScenarioGeneratorShellScripts.git

The script generator can be found in the SharkNetMessenger repository and can be built by running the ./coreScenarioGenerator.sh

TBC. I'll try to figure out a way to upload all of the SNM logs and error logs.
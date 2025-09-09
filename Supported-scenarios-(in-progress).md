# Introduction
This is a list of core and combined scenarios for the automated distributed testing of SharkNetMessenger. 

## TCP Chain

### Core Scenarios
| Scenario #| Peer Count | Message | Action Sequence | Expected Result | Actual Result | Environment |
| --------- | ---------- | --------| --------------- | --------------- | ------------- | -------- |
|CoreA1 | 2 | char / file | - Peer B opens a TCP port <br> - Peer A connects to Peer B on this port <br> - Peer A sends a message | Peer B receives the message | | //TODO|
|CoreA2 | 2 | char / file | - Peer A opens a TCP port <br> - Peer B connects to Peer A on this port <br> - Peer B sends a message | Peer A receives the message | | |
|CoreB1 | 2 | char / file |- Peer A sends a message <br> - Peer B opens a TCP port <br> - Peer A connects to Peer B through this port <br> | Peer B receives the message | | |
|CoreB2 | 2 | char / file |- Peer B sends a message <br> - Peer A opens a TCP port <br> - Peer B connects to Peer A through this port <br> | Peer A receives the message | | |

### Combined Scenarios
The action sequences of the integrated core scenarios will be referred to by the names of the scenarios.
| Scenario #| Peer Count | Message | Action Sequence | Expected Result | Actual Result |
| --------- | ---------- | --------| --------------- | --------------- | ------------- |
|CoreA1_Dis | 2 | char/file | [Core_A1](#TCP_Chain#Core_Scenarios), A disconnects from B,  [Core_A1](#Core_Scenarios). | B receives the message. |
|CoreA2-Dis | 2 | char/file |  [Core_A2](#TCP_Chain#Core_Scenarios), B disconnects from A,  [Core_A2](#Core_Scenarios). | A receives the message. |
|CoreB1-Dis | 2 | char / file | [Core_B1](#TCP_Chain#Core_Scenarios), A disconnects from B, [Core_B1](#Core_Scenarios). | B receives the message. |
|CoreB2-Dis | 2 | char / file | [Core_B2](#TCP_Chain#Core_Scenarios), B disconnects from A, [Core_B2](#Core_Scenarios). | A receives the message.|
tbc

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
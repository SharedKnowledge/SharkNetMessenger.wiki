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
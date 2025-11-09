# Introduction
This is a list of core and combined scenarios for the automated distributed testing of SharkNetMessenger. 

## TCP Chain

### Core Scenarios
| Scenario #| Peer Count | Message | Action Sequence | Expected Result | PeerA | PeerB |
| --------- | ---------- | --------| --------------- | --------------- | ------------- | ---- |
|CoreA1 | 2 | char | - Peer B opens a TCP port <br> - Peer A connects to Peer B on this port <br> - Peer A sends a message | Peer B receives the message | wait 6000 <br> connectTCP FILLER_IP 4444 <br> wait 6000 <br> sendMessage TCPChain_CoreA1 sn/characters<br>wait 5000 <br> lsMessages <br> exit| openTCP 4444 <br> wait 36000 <br> wait 5000 <br> lsMessages <br> exit|
|CoreA2 | 2 | char | - Peer A opens a TCP port <br> - Peer B connects to Peer A on this port <br> - Peer B sends a message | Peer A receives the message | openTCP 4444 <br> wait 36000 <br> wait 5000 <br> lsMessages <br> exit| wait 6000 <br> connectTCP FILLER_IP 4444 <br> wait 6000 <br> sendMessage TCPChain_CoreA2 sn/characters <br> wait 5000 <br> lsMessages <br> exit|
|CoreB1 | 2 | char |- Peer A sends a message <br> - Peer B opens a TCP port <br> - Peer A connects to Peer B through this port <br> | Peer B receives the message |wait 2000 <br> sendMessage TCPChain_CoreB1 sn/characters <br> wait 6000 <br> connectTCP FILLER_IP 4444 <br> lsMessages <br> exit | openTCP 4444 <br> wait 36000 <br> lsMessages <br> exit |
|CoreB2 | 2 | char |- Peer B sends a message <br> - Peer A opens a TCP port <br> - Peer B connects to Peer A through this port <br> | Peer A receives the message | openTCP 4444 <br> wait 36000 <br> wait 5000 <br> lsMessages <br> exit| wait 2000 <br> sendMessage TCPChain_CoreB2 sn/characters <br> wait 6000 <br> connectTCP FILLER_IP 4444 <br> wait 5000 <br> lsMessages <br> exit |

### Combined Scenarios
The action sequences of the integrated core scenarios will be referred to by the names of the scenarios.
| Scenario #| Peer Count | Message | Action Sequence | Expected Result | PeerA | PeerB |
| --------- | ---------- | --------| --------------- | --------------- | ------|------ |
|CoreA1_Dis | 2 | char | [Core_A1](#TCP_Chain#Core_Scenarios), <br> A disconnects from B,  [Core_A1](#Core_Scenarios). | B receives the message. | wait 6000 <br> connectTCP localhost 4444 <br> wait 6000 <br> sendMessage TCPChain_CoreA1 sn/characters <br> closeEncounter 1 <br> wait 3000 <br> wait 6000 <br> connectTCP localhost 4444 <br> wait 6000 <br> sendMessage TCPChain_CoreA1 sn/characters <br> wait 5000 <br> lsMessages <br> exit|openTCP 4444 <br> wait 36000 <br> wait 5000 <br> lsMessages <br> exit|
|CoreA2-Dis | 2 | char |  [Core_A2](#TCP_Chain#Core_Scenarios), <br> B disconnects from A,  [Core_A2](#Core_Scenarios). | A receives the message. | openTCP 4444 <br> wait 36000 <br> wait 5000 <br> lsMessages <br> exit | wait 6000 <br> connectTCP localhost 4444 <br> wait 6000 <br> sendMessage TCPChain_CoreA2 sn/characters <br> closeEncounter 1 <br> wait 3000 <br> wait 6000 <br> connectTCP localhost 4444 <br> wait 6000 <br> sendMessage TCPChain_CoreA2 sn/characters <br> wait 5000 <br> lsMessages <br> exit |
|CoreB1-Dis | 2 | char | [Core_B1](#TCP_Chain#Core_Scenarios), <br> A disconnects from B, [Core_B1](#Core_Scenarios). | B receives the message. | wait 2000<br>sendMessage TCPChain_CoreB1 sn/characters<br>wait 6000<br>connectTCP FILLER_IP 4444<br>closeEncounter 1<br>wait 6000<br>wait 2000<br>sendMessage TCPChain_CoreB1 sn/characters<br>wait 6000<br>connectTCP FILLER_IP 4444<br>wait 6000<br>wait 5000<br>lsMessages<br>exit| openTCP 4444 <br> wait 36000 <br> wait 5000  <br> lsMessages <br> exit|
|CoreB2-Dis | 2 | char | [Core_B2](#TCP_Chain#Core_Scenarios), <br> B disconnects from A, [Core_B2](#Core_Scenarios). | A receives the message.| openTCP 4444 <br> wait 36000 <br> wait 5000 <br> lsMessages <br> exit | wait 2000 <br> sendMessage TCPChain_CoreB2 sn/characters <br> wait 6000 <br> connectTCP localhost 4444 <br> closeEncounter 1 <br> wait 6000 <br> wait 2000 <br> sendMessage TCPChain_CoreB2  <br> sn/characters <br> wait 6000 <br> connectTCP localhost 4444 <br> wait 6000 <br> wait 5000 <br> lsMessages <br> exit |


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
HubCore1
DEBUG: folderName=HubCore1 name_lc=hubcore1 containsDis=no allowEncounter=yes countA=0 countB=0
PeerA: pass: Open encounter established.
HubCore1
PeerB: pass: Open encounter established.
HubCore2
DEBUG: folderName=HubCore2 name_lc=hubcore2 containsDis=no allowEncounter=yes countA=0 countB=0
PeerA: pass: Open encounter established.
HubCore2
PeerB: pass: Open encounter established.
HubCoreA1
DEBUG: folderName=HubCoreA1 name_lc=hubcorea1 containsDis=no allowEncounter=no countA=1 countB=1
PeerA: pass: Message sent/received successfully.
HubCoreA1
PeerB: pass: Message sent/received successfully.
HubCoreA1_Dis
DEBUG: folderName=HubCoreA1_Dis name_lc=hubcorea1_dis containsDis=yes allowEncounter=no countA=1 countB=1
PeerA: pass: Message sent/received successfully.
HubCoreA1_Dis
PeerB: pass: Message sent/received successfully.
HubCoreA2
DEBUG: folderName=HubCoreA2 name_lc=hubcorea2 containsDis=no allowEncounter=no countA=1 countB=1
PeerA: pass: Message sent/received successfully.
HubCoreA2
PeerB: pass: Message sent/received successfully.
HubCoreA2_Dis
DEBUG: folderName=HubCoreA2_Dis name_lc=hubcorea2_dis containsDis=yes allowEncounter=no countA=0 countB=1
PeerA: fail
HubCoreA2_Dis
PeerB: pass: Message sent/received successfully.
HubCoreB1
DEBUG: folderName=HubCoreB1 name_lc=hubcoreb1 containsDis=no allowEncounter=no countA=1 countB=1
PeerA: pass: Message sent/received successfully.
HubCoreB1
PeerB: pass: Message sent/received successfully.
HubCoreB1_Dis
DEBUG: folderName=HubCoreB1_Dis name_lc=hubcoreb1_dis containsDis=yes allowEncounter=no countA=1 countB=1
PeerA: pass: Message sent/received successfully.
HubCoreB1_Dis
PeerB: pass: Message sent/received successfully.
HubCoreB2
DEBUG: folderName=HubCoreB2 name_lc=hubcoreb2 containsDis=no allowEncounter=no countA=1 countB=0
PeerA: pass: Message sent/received successfully.
HubCoreB2
PeerB: fail
HubCoreB2_Dis
DEBUG: folderName=HubCoreB2_Dis name_lc=hubcoreb2_dis containsDis=yes allowEncounter=no countA=1 countB=1
PeerA: pass: Message sent/received successfully.
HubCoreB2_Dis
PeerB: pass: Message sent/received successfully.
CoreA1
DEBUG: folderName=CoreA1 name_lc=corea1 containsDis=no countA=1 countB=1
PeerA: pass: Message sent/received successfully.
CoreA1
PeerB: pass: Message sent/received successfully.
CoreA1_Dis
DEBUG: folderName=CoreA1_Dis name_lc=corea1_dis containsDis=yes countA=0 countB=0
PeerA: fail: One or both messages failed.
CoreA1_Dis
PeerB: fail: One or both messages failed.
CoreA2
DEBUG: folderName=CoreA2 name_lc=corea2 containsDis=no countA=1 countB=1
PeerA: pass: Message sent/received successfully.
CoreA2
PeerB: pass: Message sent/received successfully.
CoreA2_Dis
DEBUG: folderName=CoreA2_Dis name_lc=corea2_dis containsDis=yes countA=0 countB=0
PeerA: fail: One or both messages failed.
CoreA2_Dis
PeerB: fail: One or both messages failed.
CoreB1
DEBUG: folderName=CoreB1 name_lc=coreb1 containsDis=no countA=1 countB=0
PeerA: pass: Message sent/received successfully.
CoreB1
PeerB: fail
CoreB1_Dis
DEBUG: folderName=CoreB1_Dis name_lc=coreb1_dis containsDis=yes countA=0 countB=0
PeerA: fail: One or both messages failed.
CoreB1_Dis
PeerB: fail: One or both messages failed.
CoreB2
DEBUG: folderName=CoreB2 name_lc=coreb2 containsDis=no countA=1 countB=1
PeerA: pass: Message sent/received successfully.
CoreB2
PeerB: pass: Message sent/received successfully.
CoreB2_Dis
DEBUG: folderName=CoreB2_Dis name_lc=coreb2_dis containsDis=yes countA=0 countB=0
PeerA: fail: One or both messages failed.
CoreB2_Dis
PeerB: fail: One or both messages failed.
Test files [here](LINK!!!)
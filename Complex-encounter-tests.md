# A few words
Basic encounter tests establish a connection once. We need to test more more complex situations in which connections are established, disconnected, re-eastablished. We need to test more complex structures. In essence, we provide more complex test blocks based on the basic building. Hopefully they can help to build even more complex field tests.

# Scenarios

| Scenario | #Peers | Message | Action Sequence | Expected Result | Scripts |
| --------- | ---------- | --------| --------------- | --------------- | ------|
|CoreA1_Dis | 2 | char | [Core_A1](#TCP_Chain#Core_Scenarios); A disconnects from B;  [Core_A1](#Core_Scenarios). | B received 2 messages | [v1](https://github.com/SharedKnowledge/SharkNetMessenger/blob/master/alpha_testing/testScripts/TCPCoreA1_Dis/v1/)|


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


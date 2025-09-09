# TCP Kette

| Test #    | Peer Count | File Size | Ablauf                                                                                                                                                                    | Ergebnis |
| --------- | ---------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| TCP_1 | 3          | 200 kB    | - alle peers gleichzeitig verbunden<br>-der letzte Peer sendet ein File                                                                                                   |          |
| TCP_2 | 3          | 200 kB    | - Peers gleichzeitig online,<br>- jeder Peer sendet eine Nachricht mit einem File                                                                                         |          |
| TCP_3 | 3          | 200 kB    | - der erste Peer geht zuerst online, schickt Nachricht mit dem file.<br>- Peers kommen nach und nach dazu                                                                 |          |
| TCP_4 | 3          | 200 kB    | - Peers verbinden sich miteinander<br>- P3 sendet Nachricht<br>- p2 baut die Verbindung zum Peer3 ab<br>- sendet noch eine Nachricht<br>- baut die Verbindung wieder auf. |          |
| 5         | 3          | 200 kB    | - ENCRYPTION?                                                                                                                                                             |          |

# Hub

| Test # | Peer count | File Size | Ablauf                                                                                                                                                                                                                                                      |
| ------ | ---------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| hub_1      | 3          | 200 kB    | - Host startet einen Hub<br>- alle Peers  verbinden sich mit dem Hub<br>- Ein Peer sendet eine Nachricht<br>                                                                                                                                                |
| hub_2      | 3          | 200 kB    | - Host startet Hub<br>- Peer 1 verbindet sich mit dem Hub<br>- Peer 1 sendet eine Nachricht<br>- alle Peers verbinden sich mit Peer 1                                                                                                                       |
| hub_3      | 3          | 200 kB    | - Host startet einen Hub<br>- Peer 1 verbindet sich mit dem Hub<br>- Peer 1 sendet eine Nachricht<br>- alle Peers verbinden sich miteinander als Kette (? nötig?)                                                                                           |
| hub_4      | 3          | 200 kB    | - Peer 1 startet einen Hub<br>- verbindet sich mit dem Hub<br>- Peer 2 verbindet sich mit dem Hub<br>- Peer 1 und 2 schicken jeweils eine Nachricht<br>- Peer 3 verbindet sich mit dem Hub                                                                  |
| hub_5      | 2          | 200 kB    | - Host startet einen Hub<br>- Peer 1 verbindet sich mit dem Hub<br>- Peer 1 sendet eine Nachricht<br>- Peer 2 verbindet sich mit dem Hub<br>- Peer 1 baut die Verbindung ab<br>- Peer 2 sendet eine Nachricht<br>- Peer 1 verbindet sich wieder mit dem Hub |
|        |            |           |                                                                                                                                                                                                                                                             |

The corresponding scripts can be found [here](https://github.com/cemreozen/SharkNetMessenger-Test-Scripts).
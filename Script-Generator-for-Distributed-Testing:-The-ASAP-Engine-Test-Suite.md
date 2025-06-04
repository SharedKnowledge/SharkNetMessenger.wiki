# General
This page serves as a user manual to use the program stored in the package src/ASAPEngineTestSuite.

---
## Introduction
The script generator's main goal is the output of command lists for test actors to execute. At the moment the generator covers two network topologies using TCP, namely the star and chain formations. The former consists of a central node communicating directly with other nodes. In the latter all peers, except for the first peer, connect to the previous peer, forming a linear path spanning over all of the nodes.

## Test Structure:
### Terminology:
#### Test Scenario Script:
A list of commands that are executed by the primary actors of the test scenarios. A test script is a text file containing a list of commands to be passed to the SharkNetMessenger CLI.

> Note: Commands passed this way will be executed in a cascade. No interference is possible due to the speed of execution.
##### Example script:
```
sendMessage HelloWorld
openTCP 9999
connectTCP 123.4.56.000 4444
lsMessages
closeTCP 9999
exit
```
###  Messenger Log:
The SharkNetMessenger provides users with an interactive command-line interface. For testing and evaluation purposes, we redirect standard output to a file called the 'messenger log'.

>Example usage:
```sh
cat runScenarioAlice.txt | java -jar SharkNetMessenger.jar Alice 2 > snm_Alice.txt
```
> Firstly, the scenario scripts are piped as command line arguments. Secondly, the messenger's output is redirected to a text file.

### ASAP Log:
This log is created and written to by the messenger process by the [ASAP Engine](link). It keeps track of the processes regarding the ASAP Peers, the ASAP hub, SharkPKI and all communications. For more detail on the ASAP/Shark Protocol, visit []() (this is a nice way of saying i dont know). 
It is part of the resulting test evaluation. 
### Actors and Roles
The test is intended to contain three main types of actors.
#### 1. Test Host
The test host is the entity responsible for the generation of the test scripts and distribution of necessary information such as IP addresses and scenario scripts containing the commands to be executed by the wrapper and subject peers. The host also collects the ASAP Engine and SharkNetMessenger logs when a  test run concludes.

#### 2. Peer Wrapper
The peer wrapper is the entity, which is responsible for filtering the correct scenario to be passed to the subject peer and sequentially the collection of the ASAP and SharkNetMessenger logs of the peer under its responsibility, to be forwarded to the test host. There is one wrapper peer folder per subject peer.

#### 3. Primary test actor Peers (P1-Pn)
The subject peers are the nodes which execute the test scenarios. The logs they produce during the execution of the scenario make up the result of each test.

In addition to the communication between the subject peers, the file transfer between the wrapper peers and the test host also carry out the file transfer using SharkNetMessenger.

### Processes and Phases

> There is only one precondition for a test run on TCP to be initialised, which is that a node participating in a test needs to possess the IP address of the host. There is currently no other way for a participant to receive the files using SNM.

There are three (?) phases of a test run.
#### Phase 1:
The first phase is the communication between the test host and the wrapper peers.
- The test host starts the messenger and opens a port for incoming connections.
- The wrapper peers connect to the test host through its TCP port (default port number: 9999).
- Each participating node writes its IP address to a file. The wrapper peers transfer this file over to the test host.
- The gossip protocol ensures that every node receives each file containing the IP addresses of a test participant.
> *Note: It is not necessary in every scenario that all peers are provided with each address. The wrapper peer is responsible for passing the right file name onto the subject peer to guarantee the correct execution.*

- The host, on the other hand, sends all of the command lists of the scenarios the wrapper peers and the test subject peers will execute.
- As soon as the file transfer is completed on both sides, the first phase concludes.
- The host and the wrappers stay active during the upcoming phases.

#### Phase 2:
- The wrapper peer starts its subject peer using the correct scenario. The correct scenario can be identified by the index, which must match that of the executing peer.
- The subject peer starts its own process running the SNM to execute the commands listed in the scenario.
    - This process automatically creates a log file named `asapLogs<peerName>.txt`. The output of the CLI of the Messenger should be redirected onto a file called `snm_<PeerName>.txt` for the correct usage of the generated scripts in the next phase.
- As soon as the execution of the test scenarios are completed by the subject peers, this phase is concluded.

#### Phase 3:
- The final phase plays out between the wrapper peers and the test host.
- The wrapper peers transfer the ASAP engine and SNM logs to the test host for evaluation.
- The final phase and thus the test concludes, as soon as all of the file transfer attempts by the wrapper peers finalize, regardless of success.

It is then recommended to archive the test host directory, in order to store test results of each execution separately.
> *Attention: File transfer using SNM does not differentiate between files with identical names. This may disturb test results if not paid attention to, since only the first file under the same name is saved in the root of the running directory and is not overwritten by subsequent identically named files.*

It is regarded as a success if both log files of each peer reach the test host. As of June 2025, the evaluation and detailed analyses of the logs are left to the user. This page will be updated in the case of the release of an evaluation helper tool.

# Script Generator: Structure and usage
## Usage
### Input
The script generator requires the following parameters as input:
- the host IP address
- scenario index (As of June 2025 only 0 and 1 are implemented (See [Introduction](#Introduction) above).
- peer count
- numerical size of file to be transferred in the test scenario 
- the unit of the file size (currently supported units: Bytes, KB, MB, GB)
- name of the aforementioned file

to generate the following:
### Output
- the specific test scenario customised to each peer
- Host command list to distribute the test scenarios
- Wrapper peer command list to send IP address and receive the test scenarios
- Wrapper peer command list to send the subject peer logs to host
- A file with the specified size and name, if no file under the given name exists in the directory root.

There are currently two supported ways of providing input.
---
#### Alternative 1:
The first option is to provide the path to a file containing the parameters in the form of
```
key : value
```
The generator parses the file and assigns the correct test parameters. The listing order of the parameters is irrelevant.

#### Alternative 2:
Another way to input parameters is to pass them as command line arguments while calling the program on the console.
This variant requires the parameters to be passed in a certain order, which matches the order listed under the header [Input](#Input).
An example program call on the console should look like:
```
java -jar ScriptGenerator.jar localhost 1 4 200 MB testFile.txt
```
Due to the fixed order, it is not possible to skip an intermediate parameter in this variant. However, a parameter can be left empty if no other parameters follow it. (A more robust input handling algorithm will be implemented.)

```EXAMPLE``` //TODO

In any case, if information is detected as missing, it will be replaced by default values.
### The default values are:
|**Parameter**|**Value**|
|---|:---:|
|Host IP address| localhost | 
|Scenario Index| 0 (TCP, star topology)|
|Peer Count| 5 |
|File Size (num) | 100 |
|File Size (unit) | KB |
|File Name | 100KB.txt|

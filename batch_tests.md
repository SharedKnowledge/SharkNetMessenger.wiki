# Batch Tests
This page explains the test concept for load testing the messenger.

Suppose you have two peers exchanging messages with each other. You would like to know if each message was send and received correctly. For this purpose you can create a .csv file with the wanted instructions. At the end of testing, you can create two log files for each peer.
Those files are stored as .csv and contain important meta data for the transmitted and received messages. One can use these files to compare the send messages to the received ones.

<p align="center">
<img src="https://github.com/SharedKnowledge/SharkMessenger/blob/master/docsImages/testInOutFile.png" width="650" />
</p>

# File Structures
For a single peer there are a total of 3 .csv files. One contains the instructions and the other ones log the results.

## Test Script
The test script contains the instructions necessary for the test execution. It is structured in the following way:

[commandName] [parameters]

1. The command name is the name of the command to be executed. Make sure, that the necessary commands are added to the SharkMessengerUI beforehand.
2. Some commands need parameters in form of strings. Add them separated from the commandName with a space. If given multiple parameters make sure to separate them with a space as well. If needed parameters are not supplied, the command will fail to execute.

## In/Out Scripts

These contain the results of the testing procedure. They both have a similar structure to allow easy comparison. The one used for logging the outgoing traffic is called <testRunID>_tx_<peerID>.csv and the one for logging incoming traffic is called <testRunID>_rx_<peerID>.csv.
For the tx file:

* sender,receiver,uri,id

    * For the rx file:

* sender,receiver,uri,id,creationTime,receivedTime

    * Before the logging of a channels dedicated messages, the received message count of the TestListener is written first.

## Detailed Usage

First you need to create the .jar of the TestUI.java. Then you start the jar with the file path (java -jar SharkMessengerTestUI.jar C:\Users\Username\Documents\myBatchFile.txt). 
Use command [exec false] to execute all the commands. If you type [exec true] the command execution will wait for the user to press Enter before performing the next command.


## Example Case

The file can be a normal .txt file. The general structure is: [command] space [argument1] space [argument2] space...[argumentN]. The next argument needs to be on a new line.
If you want Alice and Bob to send Messages to each other, both Alice and Bob will need a separate file.

### Example sendMessageTest Alice and Bob:

First create a channel with the command [mkChannel] it has the parameters:[URI][YourChannelName][boolean true = create channel even if another channel has the same URI already | boolean false = do not create new channel if another has the same URI already].
If user Alice and Bob want to talk on the same channel they need to use the same URI, the channel name can be different. 

Example: [mkChannel Channel1234 testChannel false]

Then you need the command [openTCP] [PortNumber]. 
If Alice used the command [openTCP] [PortNumberAlice] then Bob needs to connect with [connectTCP] [PortNumberAlice] [IPAdressOfAlice].

Example: Alice: [openTCP 6666]. Bob: [connectTCP 6666 127.0.0.1]

The command [sendMessageTest] will send Messages from one user to the other. It has the parameters: [repetitions][delayInMilliseconds][channelIndex][boolean true = signed][boolean true = encrypted][message][receivers]

Example: [sendMessageTest 300 10 0 false false Message1 Bob]

In the end you can save the test results with the command [saveTestResults][nameOfTheCSVFile]. 
# General

## saveLog 

Command for saving the log in a file.

arguments in following order:

* fileName - String
### example
saveLog lognumber1 

## showLog
Command for displaying the log history to the user.

This command requires no arguments.

## exit
Command for terminating the messenger.

This command requires no arguments.

# Messenger

## lsMessages
This command lists all known messages of a channel.
 arguments in following order:
* channelIndex - int
### example
lsMessages 1

## getMessageDetails
This command returns the hops of a message.

arguments in following order:
* channelURI - String
* position - int
### example
getMessageDetails Channel1 5

## lsChannel
This command lists all known channels for the peer.

This command requires no arguments.
## mkChannel
Create a channel for writing messages to it.

arguments in following order:
* channelUri - String
* channelName - String
* channelMustNotExist - boolean
### example
mkChannel Channel1 MyChannel true

## setChannelAge
This command changes channel age.


arguments in following order:
* channel - channelURI
* channelAge - String

Ages:
Stone age Messages are only exchanged within ad-hoc networks. Messages are routed. It is like a network that is based solely on oral communication – like in the stone age. Users can copy a message and forward it. That is called gossiping. An automated message routing is not provided.

Bronze age Messages are only exchanged in ad-hoc networks like in the stone age. Messages are also routed, though. User Alice could send a message to Bob. Bob would automatically forward the original message to another user, let’s say Clara. It is like exchanging paper written notes. Each peer would make forward an exact copy of each received note.

Iron age Message are exchanged even over long-range networks. Users can barely estimate risks of potential spies.
### example
setChannelAge Channel1 bronze

## rmChannel
This command removes a channel from the peers known channels.

arguments in following order:
* channel - channelURI
### example
rmChannel Channel1


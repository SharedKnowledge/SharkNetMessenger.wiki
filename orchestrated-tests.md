We need field tests in the real world. That#s the general picture: An **orchestrator** peer is fed with a number of scripts which are meant to be be performed by **tester** peers. Each **test cases** is described with a JSON file split into two sections: A mandatory section contains the actual scripts. An optional seconds section describes requirements for peer's environment, like operating system and its version. 

Here is an example describing a [basic CS scenario](./Basic-encounter-tests).
```
{
"PeerRequirements": 
[]

"Scripts": 
[
"1": "connectTCP localhost 4444;release CS;sendMessage HiFromAlice;lsMessages;"
"2": "openTCP 4444;block CS;lsMessages;wait 1000;lsMessages;"
]
}
```

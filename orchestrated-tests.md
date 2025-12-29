We need field tests in the real world. That#s the general picture: An **orchestrator** peer is fed with a number of scripts which are meant to be be performed by **tester** peers. Each **test cases** is described with a JSON file split into two sections: A mandatory section contains the actual scripts. An optional seconds section describes requirements for peer's environment, like operating system and its version. 

Here is an example:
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

This test case file describes a [basic CS scenario](./Basic-encounter-tests). Obviously, we have a synchronisation problem. Both peers have to start more or less at the same time. 

The **orchestrator** adds a few command before at at the end of each script.

A ```timeBomb``` is added as the very first command. It assures that no tester peer process runs for eternity in case of a failure. Each tester peer process is killed after appr. 20 minutes.

A ```block``` command follows. The orchestrator sends a corresponding ```release``` when all scripts are delivered.

An ```exit``` command is added at the end of the scripts to ensure that the a tester peer process immediately ends after a successful proformance of a test case. 

# Process and command
We need at least three SNM peers. One peer will act as orchestrator. An orchestrator is initiated by 

```
orchestrate <test case files>
```

Tester peers


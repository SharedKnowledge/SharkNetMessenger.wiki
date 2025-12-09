Version number have three parts: major.minor.buglevel

Major number describes major changes - different major version might not be compatible. Version with same major number are compatible, though.

Minor number - Reasonable changes in a major version. Maybe some improvements in performance, reliability etc. are made. Anyway, somebody decided that something deserves a higher number.

Bugrelease - we fix bugs and produce release from time to time. Nothing big but it get's (hopefully) better with each version.

Here are tested combinations for programmer libs:

| lib version | required libs versions |
| ----------- | ---------------------- |
| [Hub 0.2.0](https://github.com/SharedKnowledge/ASAPHub/releases/tag/0.2.0) | [ASAPJava 0.9.0](https://github.com/SharedKnowledge/ASAPJava/releases/tag/0.9.0) |
| [SharkPeer 0.2.0](https://github.com/SharedKnowledge/SharkPeer/releases/tag/0.2.0) | [Hub 0.2.0](https://github.com/SharedKnowledge/ASAPHub/releases/tag/0.2.0), [ASAPJava 0.9.0](https://github.com/SharedKnowledge/ASAPJava/releases/tag/0.9.0) |
| [SharkPKI 0.1.0](https://github.com/SharedKnowledge/SharkPKI/releases/tag/0.1.0) | [ASAPJava 0.9.0](https://github.com/SharedKnowledge/ASAPJava/releases/tag/0.9.0) |
| [SharkNetMessenger 0.1.0 CLI](https://github.com/SharedKnowledge/SharkNetMessenger/releases/tag/0.1.0_cli) | ASAPJava 0.9.0, ASAPHub 0.2.0, SharkPKI 0.1.0, SharkPeer 0.2.0 |

Apps come in a bundle - meaning all required libs are part of the jar. This table is just for information.

|  app version | used libs/version |
| ------------ | --------------- |
| [SharkNetMessenger 0.1.0 CLI](https://github.com/SharedKnowledge/SharkNetMessenger/releases/tag/0.1.0_cli) | ASAPJava 0.9.0, ASAPHub 0.2.0, SharkPKI 0.1.0, SharkPeer 0.2.0 |


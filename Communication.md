This project use a client-server communication. So this page will be use to make it more clear.

The client will for example send to the server his new position. It is done with a "packet" composed by a header, a content and a footer. the header is used to made a difference between a packet and an other.

# Header
| Packet Name   | Refered Hex   |
| ------------- | ------------- |
| **PLAYER**    |               |
| NEWJOINER 	| 00            |
| NEWPLAYER 	| 01            |
| POSITION 	| 02            |
| REMOVEPLAYER 	| 03            |
| **GAME**      |               |
| JOIN 		| 10            |
| QUIT 		| 11            |
| WELCOME 	| 12            |
| VERSION 	| 13            |
| LEVEL 	| 14            |
| RECEPTION	| 15            |

# Content
## NEWJOINER
00 + message sous la forme d'un string convertis en byte
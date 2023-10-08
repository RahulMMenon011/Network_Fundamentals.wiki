1.Download the BitTorrent software from the given link https://www.bittorrent.com/. 

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/0b4a1279-4a18-4ca7-9066-a5ce0466b85a)

2.Then download any one Torrent file and then save it on your device.

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/987560f1-72b0-42f2-9825-206f80a43e96)
 
3.Open Wireshark in the background by choosing the appropriate interface.

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/a7b65974-f9d7-40f5-9371-db3f9475c5f7)

4.Then open your torrent file and start the download at least 20%. Stop the capture and document the answers tothe following questions:

a)Give a detailed study about the working of BitTorrent in your downloading scenario b)Working of BitTorrent.

The user's BitTorrent client contacts the tracker server and registers itself as a peer wanting to download/upload the file. The tracker server responds with a list of peers and seeds who are currently sharing the file or downloading it. The downloading peer selects a few peers from the list and establishes connections with them. The downloading peer requests specific pieces of the file from the connected peers. Peers respond by sending the requested pieces to the downloading peer. While downloading, the peer also starts uploading the pieces it has to other peers.

c)Protocol LevelAnalysis

Handshake: Initiating communication, peers exchange handshake messages containing protocol identifiers, info_hash, and peer_id. 
Choke/Unchoke: Used for flow control. Peers can stop sending or resume sending to specific peers. 
Have: Sent when a peer has downloaded a specific piece. 
Bitfield: Indicates which pieces a peer has. Request: Sent to request a specific piece from another peer. 
Piece: Contains a piece of the file requested by another peer. 
Port: Sent by a peer to inform about its listening port for incoming connections

d)Tracker’s status.

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/d9591ced-f746-4c82-8b4a-be52c1c0db0b)

e)DHT status

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/8a5787aa-b49f-4a86-aee4-0a56cda713be)


f)Identify other peers involved in the communication 

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/fd0bdf72-58a6-4a07-b847-1cabacf3f07a)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/09b80354-23bf-4efb-b1c0-ac09c7d3d4f3)


g)Try to identify the name of the file downloaded.

file name: Ragna Crimson

![Screenshot 2023-10-08 114149](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/656af60d-0f81-46f2-9417-027bc9f94192)

5.Try to export the 20% of data you have captured as traffic in Wireshark while downloading filesin Torrent.

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/b68a50c9-865a-4141-89da-cd7fb0c86b9e)

6.Afterthe Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/4162e7ff-ec73-4c90-8a8f-13c790e88093)


Downloading involves more varied requests for different pieces of the file. Seeding - Seeders mainly upload pieces of the file to other peers, and the uploading traffic is usually more consistent

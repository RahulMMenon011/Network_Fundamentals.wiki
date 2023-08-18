TCP

1) a)What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?
   IP address: 192.168.1.102
   Source port: 1161

![Screenshot 2023-08-11 155111](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/857ed90c-8261-4ef9-bd7d-7c539dd28858)

b)What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection?

 Destination port: 80
 IP Address:192.168.1.102

![Screenshot 2023-08-11 155454](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e79467b1-d695-4e01-a146-1711027affad)

c)What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment?

![Screenshot 2023-08-11 160258](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e236991b-69b0-481c-b4ab-cbcb97e3e0e6)

d)What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment?

![Screenshot 2023-08-11 161232](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/634a3fb6-96ee-4a16-a49b-55b8993028ac)

e)What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field?

Sequence number of the TCP segment is 1

![Screenshot 2023-08-11 162406](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/c0cd44d4-6a9a-47ab-a46b-6034c5b86504)

f)Plot the RTT graph using Wireshark.

![Screenshot 2023-08-12 215444](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/88a779ed-a13e-4718-8378-db4110e9f0b7)

g)What is the length of each of the first six TCP segments (HTTP POST)?
 First six packet along with post

![Screenshot 2023-08-11 200657](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/4fbc0c99-0177-4495-a492-8d41d3fc9cd1)

![Screenshot 2023-08-12 215536](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/94f999e8-3a1c-48ad-9c95-3b80da8be0a0)

h)Are there any retransmitted segments in the trace file? What did you check for (in the trace) in order to answer this question?

 No retransmission occurs since the iRTT field remains the same for all.

![260040950-1ffa5669-6909-4e08-942a-e91117ddc9ac](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/6b50abbf-6fdd-462f-8fe7-11d1ecbe424e)

![Screenshot 2023-08-11 202907](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/3c95bc4a-2b17-44a2-8569-09f75af70852)

i)What is the throughput (bytes transferred per unit time) for the TCP connection? Explain how you calculated this value.

![Screenshot 2023-08-12 215509](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/79f756ca-9687-47b6-b474-e7df277e1655)

The throughput is bytes transfered/time.

UDP

j)Select one UDP packet from your trace. From this packet, determine how many fields the are in the UDP header. Name these fields

![Screenshot 2023-08-11 210906](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/7a7eb7b3-453e-4025-996b-547fe39895bc)

k)By consulting the displayed information in Wireshark’s packet content field for this packet, determine the length (in bytes) of each of the UDP header fields

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/996cee33-be4e-47c8-ba2b-f8bcf5a595f5)

l)The value in the Length field is the length of what? Verify your claim with your captured UDP packet

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e4ab539f-d111-40b3-9c81-95cac286eae8)

m)What is the protocol number for UDP? Give your answer in both hexadecimal and decimal notation

protocol number is 11 in hexadecimal and 17 in decimal.

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/d6a8e749-c206-4872-9016-b780c4ecee18)

n)Examine a pair of UDP packets in which your host sends the first UDP packet and the second UDP packet is a reply to this first UDP packet. (Hint: for a second packet to be sent in response to a first packet, the sender of the first packet should be the destination of the second packet). Describe the relationship between the port numbers in the two packets.

![Screenshot 2023-08-11 214723](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e486826d-2395-4f5c-a1cb-8ceb42ee6adc)
![Screenshot 2023-08-11 215017](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/2be53ce4-9b27-4221-baec-732feed377c0)

The source port of the UDP packet sent by the host is the same as the destination port of the reply packet, and the destination port of the UDP packet sent by the host is the same as the source port of the reply packet.

































   
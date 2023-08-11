1) a. What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?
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

![Screenshot 2023-08-11 162959](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/27d4f52a-5d39-4a7a-b536-24d3145e7f05)

g)What is the length of each of the first six TCP segments (HTTP POST)?










   
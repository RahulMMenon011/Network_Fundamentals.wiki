1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.
a. What is the 48-bit Ethernet address of your computer?

![Screenshot 2023-08-24 213110](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e46c4feb-e6d5-4f70-b962-e065f3f13386)

b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet address of gaia.cs.umass.edu? What device has this as its Ethernet address?

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/40fb31e8-f84f-4739-8b04-a1877fc4e1d1)

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e6fae63a-eff0-4725-9e68-91b5ba15f9bd)

The hex value of the 2 byte frame field is 0x0800 . It corresponds to IPV4 protocol.

2. Answer the following questions based on the contents of the Ethernet frame containing the first byte of the HTTP response message.

a. What is the value of the Ethernet source address?

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/f7218ac6-5952-494f-a056-8cae2de81978)

b. What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/6d2a8714-35b6-4016-bac5-8872348b9f89)

it is the ethernet adress of my computer

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/5976d736-878a-4b28-9ea5-298a4d671bdf)

3. Answer the following questions based on the contents of the ARP Request packets.

a. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP request message?

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/fe06bf6e-2f65-40d9-948e-0ea88f61bb78)


b. Give the hexadecimal value for the two-byte Ethernet Frame type field.

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/b533ddc6-b25c-44e6-a416-05bcd2fbe8ac)

c. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/19a666fc-b92e-4cae-b007-62229058030c)

d. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/ec0314dc-c2d7-4e63-a389-97bef8b0d6e6)

0x0001

e. Does the ARP message contain the IP address of the sender?

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/62d0153e-dc4c-45a0-a6e6-b9dc1d3b197c)

f. Where in the ARP request does the “question” appear – the Ethernet address of the machine whose corresponding IP address is being queried?

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/fee68ad6-0ce4-4647-80c7-f428940972c2)

4. Answer the following questions based on the contents of the ARP Reply packets.

a. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![Screenshot 2023-08-24 222112](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/00638056-9dbe-498f-92e8-85b8ae0ccee6)

It begins at 20-21 st field.

b. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?

![Screenshot 2023-08-24 222354](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/1a40a2c9-3a72-48ab-8b7b-895d383453a6)

The value of the OPCODE field within the arp payload in response packet is 2.

c. Where in the ARP message does the “answer” to the earlier ARP request appear – the IP address of the machine having the Ethernet address whose corresponding IP address is being queried?

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/b0176056-e737-4647-a7fb-fcc18f0af803)

d. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?

Source

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/62e87d14-c062-440e-96ac-e5a20f37ebdf)

Destination

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/1068ede0-7531-4550-b459-ab3a6464c0d4)

e. There is yet another computer on this network, as indicated by packet 6 – another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?

There is no reply in this trace, because we are not at the machine that sent the request. The ARP request is broadcast, but arp reply is an unicast packet, only the targeted machine will receive it or the specified device with that ip may be down in the network or we can say that device specified may 
have changed the ip address.




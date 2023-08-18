1
a)ipconfig /release

![Screenshot 2023-08-18 210316](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/a94e3f26-b5ad-4a7c-9b5c-e1a7ba2a1edd)

b)started the wireshark packet sniffer

c)ipconfig /renew

![Screenshot 2023-08-18 211431](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/1bfcc31a-0d35-4df6-a606-2ecf41a11681)

d)entered ipconfig /renew again

![Screenshot 2023-08-18 211619](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e2583111-6397-48e6-a3d1-6c7aa1ec5627)

e)entered ipconfig /release to release the previously allocated ip

![Screenshot 2023-08-18 212102](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/90839876-4765-46d9-ba89-dd1d0442ab7c)

f)finally entered the ipconfig /renew command

![Screenshot 2023-08-18 212216](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e914c6bd-3b49-44d8-9216-d41ccfc6d70b)

g)stopped wireshark packet capture

![Screenshot 2023-08-18 212332](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/1eec7f81-6c5c-4723-8804-83a21dd54457)

2)
a)Are DHCP messages sent over UDP or TCP?
 The DHCP messages are sent over UDP
![Screenshot 2023-08-18 212920](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/b6cd5765-d136-4554-b597-6dde07cc12f9)

b)Timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server.

![Screenshot 2023-08-18 213656](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/72f9700c-6360-4a56-9318-8e24b0e766ae)

c)What is the link-layer (e.g., Ethernet) address of your host?

![Screenshot 2023-08-18 214628](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/5f890554-1586-46b8-bc0d-869b323ded99)

d)What values in the DHCP discover message differentiate this message from the DHCP request message?

DHCP Discover

![Screenshot 2023-08-18 214951](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/9a186315-cf59-4c79-af88-f3a9d334486e)

DHCP Request

![Screenshot 2023-08-18 215033](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/b54444ab-22af-405d-96de-f5c1722cdd79)

e)Transaction ID of first 4
![Screenshot 2023-08-18 220526](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/99f5582e-0247-4de7-bfbc-158f533602c1)

Transaction ID for 2nd set
![Screenshot 2023-08-18 220627](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/7d56fab6-90e0-42ba-90e9-08d34b63c14b)

Transaction ID, a random number chosen by the client, used by the client and server to associate messages and responses between a client and a server.

f)A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.

![Screenshot 2023-08-18 221231](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/97641bdb-e5c1-4380-a8e0-e4532859ffbe)

g)What is the IP address of your DHCP server?

IP address is 192.168.1.124

h)What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address

![Screenshot 2023-08-18 222834](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/96989cdd-48fa-40f8-bdb1-0ee41883d93a)

![Screenshot 2023-08-18 223506](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/b4f69637-96c1-4f83-a2a5-668a5e2be986)

i)In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP address of the agent?

![Screenshot 2023-08-18 224108](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/d459b5d4-ae75-4bbd-9f66-c9867637bf17)

There is no relay agent in our experiment

j) The subnet mask line tells the client which subnet mask to use. The router line indicates where the client should send messages by default.

k)The client accepts the IP address given in the oﬀer message within the request message. After being oﬀered the IP address 192.168.1.101 in the oﬀer message, my client sent back a message further requesting that speciﬁc IP address.

l)Lease time

The purpose of lease time is to tell the client how long they can use the speciﬁc IP address assigned by the server before they will have to be assigned a new one.The lease time in my experiment is 86400 seconds or 1 day

![Screenshot 2023-08-18 224935](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/bcc58a7c-0f62-4b60-b12a-def99fa8176a)

m)Purpose of release message

The purpose of the release message is to release the IP address back to the server.There is no veriﬁcation that the release message has been received by the server.If the message is lost, the client releases the IP address, but the server will not reassign that address until the clients lease on the address expires.

n)Yes ARP message is sent as a brodcast message during DHCP packet exchange period

![Screenshot 2023-08-18 230112](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/c971ed88-2774-428a-a42c-9862d3048976)

To obtain a specific MAC address when an IP address is known, by broadcasting an ARP request message to all devices on a particular Ethernet network
To use the gathered information to create a viewable table of IP address to MAC address mappings





































2) Task 1 we need 3 VMs

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/3aab6702-2eed-4dde-8583-0a4564aca16f)

VPN client can communicate with server

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/17be92cf-4308-4e54-8531-8a0a0ec4bfe5)


![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/b0947d25-c022-43c8-a173-92235e71d94b)

VPN server and Host V should be configured

VPN server

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/30b8de92-b70b-4eff-bfe1-9ea29a4faca4)

Host V

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/f123008c-67cc-464b-a755-01345b6a64db)


![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/dbeaed94-1ce6-40ae-a291-4ccf979e7d20)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/7dc1f4eb-ec62-4cbc-842c-d05636d17e08)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/a5e3b2bd-5e30-4fd8-9e3e-7e506c35f1ee)

Client is not able to communicate with Host V

Task 2 Create a TUN interface

3.1 Task 2.a Name of interface

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/1a49c3e1-bd4f-4c82-987e-954e8ff7f425)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/902530b6-94c6-4045-b694-84f5f91b112c)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/4d6d010f-9d6d-4079-b05c-d7efc52fbe3d)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/1163a6c7-ab90-42a9-98ec-37dd26c19683)

Task 2.b: Set up the TUN Interface

After running the two commands,run the "ip address" command again we can notice that ip address are assigned

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e80bc80f-fc9c-4555-94c4-12e01e6797b5)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/7f384775-9bfb-49a8-a768-32beec121ab0)

Task 2.c: Read from the TUN Interface

![278410725-468c49b3-12ed-4029-8f70-71a7b47f9ab2](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/f8732879-54d2-4054-a62b-f47caca1500d)

Task 2.d: Write to the TUN Interface

![278406519-74cf295f-8148-463f-a060-52b70c22ab7c](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/3241a965-54dc-4735-8240-0e26481a775b)

Task 3: Send the IP Packet to VPN Server Through a Tunnel

After modifing the code

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/c85c7a35-3840-4f49-8adb-e510eaa6441f)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/13cb1ccf-44bb-43da-a0cb-66bd752a8812)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/922e0398-e5eb-46e9-8ac3-97bf2d215774)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/6242bb28-5afd-49e7-9147-867413818e84)

Task 4: Set Up the VPN Server

* modify tun_server.py, so it can do the following:

* Create a TUN interface and configure it.

```
#!/usr/bin/python3

import fcntl
import struct
import os
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# The IP address is set so that it is on the same subnet
# This is not the IP address that is set on the tun_client
TUN_IP = "192.168.53.98"

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
# The tun interface name should match the name set on the tun_client
ifr = struct.pack('16sH', b'Ananthan%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the tun interface
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
os.system("ip link set dev {} up".format(ifname))

IP_A = "0.0.0.0"
PORT = 9090

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((IP_A, PORT))

while True:
  data, (ip, port) = sock.recvfrom(2048)
  print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
  pkt = IP(data)
  print("Inside: {} --> {}".format(pkt.src, pkt.dst))
```
* Get the data from the socket interface; treat the received data as an IP packet.

* Write the packet to the TUN interface

```
#!/usr/bin/python3

import fcntl
import struct
import os
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# The IP address is set so that it is on the same subnet
# This is not the IP address that is set on the tun_client
TUN_IP = "192.168.53.98"

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
# The tun interface name should match the name set on the tun_client
ifr = struct.pack('16sH', b'uk%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the tun interface
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
os.system("ip link set dev {} up".format(ifname))

IP_A = "0.0.0.0"
PORT = 9090

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
# bind the socket to the specified port
sock.bind((IP_A, PORT))

while True:
  data, (ip, port) = sock.recvfrom(2048)
  print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
  # treat the received data as an IP packet
  pkt = IP(data)
  os.write(tun, bytes(pkt))
```
Before running the modified tun server.py, we need to enable the IP forwarding. Unless specifically configured, a computer will only act as a host, not as a gateway. VPN Server needs to forward packets between the private network and the tunnel, so it needs to function as a gateway. We need to enable the IP forwarding for a computer to behave like a gateway. IP forwarding can be enabled using the following command:

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/da31aa97-2430-4ab2-a893-978df8189f8b)

Testing: If everything is set up properly, we can ping Host V from Host U. The ICMP echo request packets should eventually arrive at Host V through the tunnel. Please show your proof. It should be noted that although Host V will respond to the ICMP packets, the reply will not get back to Host U, because we have not set up everything yet. Therefore, for this task, it is sufficient to show (using Wireshark) that the ICMP packets have arrived at Host V. On the VPN Server, the code is run with sudo ./tun_server.py

On the Host U,

in one Terminal, sudo ./tun_client.py is run

in another Terminal, sudo ip route add 192.168.60.0/24 dev uk0 via 192.168.53.99 is run

On the Host V,

Wireshark packet capture is started

in a Terminal, ping 192.168.60.101 command is run

The packet capture is observed as shown in below screenshot.


















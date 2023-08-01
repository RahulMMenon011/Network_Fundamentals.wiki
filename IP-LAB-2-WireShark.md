1. Ping is used to check whether the host is up and rechable

a. Pinging google.com we send 4 packets and recived a reply from the server

![Screenshot 2023-07-31 182808](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/3eafdfbc-f089-4f13-861d-d23aa5294f54)

b. Sending 8 packets to google.com using ping -n command

![Screenshot 2023-07-31 183228](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/4fd5f8eb-2fc4-4a63-9f01-864a9d9444bf)

c. Ping localhost
it is used to check whether the computer's network connection is working properly.

![Screenshot 2023-07-31 184610](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/21afa6fa-aef8-48ba-93fb-d743a0a7a79b)

2. Tracert is used for displaying the time it takes for a packet of information to travel between a local computer and a destination IP address or domain

a.tracert over google.com

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/c2f672b7-15d7-4301-b2e9-adcbd2f439f0)

b. tracert -d over google.com

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/8dd8a79b-5932-43bd-b15d-9144d0822332)

1. 17 hops

2. The output is not same as first time, it has decreased no of hops.

![Screenshot 2023-07-31 195014](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/057a94b1-ba67-41cc-982c-586b7b6538ee)

3. Netstat

a. used netstat -r to display routing table

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/413a33ca-7760-451b-95e5-351b9278bda7)

b. used netstat -e -s to display ethernet statistics

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/b9e609c6-2379-402d-bf30-bab395ab73a7)
![Screenshot 2023-07-31 200603](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/f3240abb-5bf1-4a99-b967-29c3d092cbda)
![Screenshot 2023-07-31 200613](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/1e5b18c6-31e0-4952-bde1-5378bbf609e1)

4. nslookup is used for users to enter a host name and find out the corresponding IP address or domain name system (DNS) record

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/5451c636-ce82-404d-993d-bf03c959de6c)

a. Internet adress is 192.168.93.131

![Screenshot 2023-07-31 201639](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/7a7754c7-5a7b-4bd9-9349-39676d381390)

b. mail exchanger is smtp google.com

![Screenshot 2023-07-31 202233](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/af848a01-affb-4bff-ac6c-75b9ec99f4ef)

c name server is amazonaws

5. arp and rarp
arp is a networking protocol that is used to map a network address, such as an IP address, to a physical (MAC) address.
rarp is a protocol a physical machine in a local area network can use to request its IP address

a. using command arp -a

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/2528c14f-04d9-4903-a7bf-99edebf7b26b)

b. arp address for a particular interface

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/28c2c90f-f172-41e8-9f9f-eedd50e380c9)

c.arp -d is used to delete an arp entry

![Screenshot 2023-07-31 204820](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e93bd7ae-0414-44c9-8c2b-6043fc44f614)
![Screenshot 2023-07-31 204857](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/127214b9-5f3e-424a-9002-06cb3a7c9f56)

d arp -s is used to add an entry to the cache

![Screenshot 2023-07-31 204820](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/b03319b5-ca76-4618-b448-dce513872f42)

6.tcpdump

a. the information about the general incoming network traffic with domain names

![VirtualBox_Kali Linux_31_07_2023_21_23_391](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/c8feaeb5-8e0f-45c0-904f-af8cf47fd4d5)

b. get traffic information on a specified address

![VirtualBox_Kali Linux_31_07_2023_21_35_223](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/64c69063-d70e-4455-9875-5cf8eac9c852)

7 wireshark
1)
a. data transfered

![Screenshot (35)](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/5fc58148-3c7f-4320-8f2b-b40617e9b78e)

b source and destination ip address

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/a749bcb0-ffd8-43b9-929f-b8a659fb3de6)

c. checksum status

![Screenshot 2023-07-31 215253](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/65def140-bd73-481e-84be-bb2d921c8704)

2)
a. name and type of file is 1.jpg

b.exporting that file

![Screenshot 2023-07-31 220808](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/af625fcc-5007-48de-80cd-925bedc0f51f)
 
c. hostname

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/adf43dc6-f9e9-4e78-ab4d-578e64fcf6ad)

3)
a. password is LIMBO

![Screenshot 2023-07-31 223650](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/f8f75e21-0328-4f05-88f8-5e330c27c71d)

b Call ID

![Screenshot 2023-07-31 224845](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/4071681b-8204-49f9-96a8-170ecfa9f40a)

4)Bluetooth Devices

![Screenshot 2023-07-31 225413](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/bfdd2641-b3bd-4413-82bd-0e0d64a2d95b)

Bluetooth Adapter is ChiconyE

a)WPA handshake details

![Screenshot 2023-07-31 231037](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/07936e9c-7f45-4055-8d86-01b4d22e7586)

b)Geo Location

![Screenshot 2023-07-31 232851](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/10c3451b-d187-42e6-909f-e25d84b42128)

c) Wireless information

![Screenshot 2023-08-01 114015](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/2bdcf640-4b2e-4645-9c1e-0665d751e094)














































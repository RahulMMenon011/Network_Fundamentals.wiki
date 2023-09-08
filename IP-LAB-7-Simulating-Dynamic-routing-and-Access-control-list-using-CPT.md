1. Use RIP protocol to enable the communications between all the systems

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e2d420fa-b1aa-4be5-aa64-c70762edbf38)

Router 0

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/dcae6e66-0821-4632-988b-cf7216f7616d) 

Router 1

![Screenshot 2023-09-08 233906](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/ece192a8-adfd-4977-a029-fe2ad886a04b)

Router 2

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/6bc1a6eb-5896-459d-b72d-c5dbaec3f506)

2. Use ACL to Block the traffic from one whole network (A) to an individual host (B1) in the other network(B). Except for the individual host(B1), other hosts (B2) from that network(B) should receive the traffic from the same source network(A). 

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/e9205214-4a1c-42e6-b57d-ca105fc30eda)

*From A1 in network (AB1) to B1 in nerwork (AB2)

![Screenshot 2023-09-09 000604](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/5868e362-8822-467d-8f39-81e94a55f514)

message is not transferring to B1 form AB1 network 

From A2 in network (AB1) to B1 in nerwork (AB2),message is transferring to B2 form AB1 network and message is not transferring to B1 form AB1 network.

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/2a114420-2c4c-4886-a236-5d43302f4817)

3.Configure telnet connection on any one of the routers. After this configuration, all systems should be able to take telnet of that router.

Configure telnet connection in AB3 router (192.168.30.1)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/8a203b12-8820-4716-aa67-6eedaa2dfd5b)

accessing ACL via C1(192.168.30.2) in AB3 network (192.168.30.1)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/d12d5ce4-379a-4ba4-a7b1-baec196cee31)

accessing ACL via (192.168.10.3) in AB1 network (192.168.10.1).

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/1fe893b9-9c00-44c9-816f-10f84f283c73)

4.Create an ACL rule to block any one network from accessing only the telnet protocol of that router. But all other devices from other networks should be able to take telnet after this rule.

accessing ACL via (192.168.20.3) in AB1 network (192.168.20.1) and blocked AB1 network from AB3.

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/eb34c547-0b35-467c-b834-7c2f8f194074)

From C2 in network (AB3) to A1 and A2 in nerwork (AB1)

![image](https://github.com/RahulMMenon011/Network_Fundamentals/assets/140642506/46e13355-054a-48d2-9899-854fe351e26f)







# Scalable-LAN-Topology-Design-and-Simulation-using-GNS3
Here I will be designing the network topology of my previous workplace where I worked in a group of 7 people in an organization. As designing the network for the entire organization will be a massive task as over 1000 people worked there, I will be designing the topology only for our IT planning team as I was a project planner.
Note: This project was done during my Masters as a part of course work.
In first network, we have one router with three interfaces, two switches with a total of 7 PCs, and an internet connection via a cloud. In the second network we have one router with 2 interfaces. One with a switch (having all PCs connected) another with internet. Here, our network design evaluation objectives are:

1.To ensure good performance by providing sufficient bandwidth and low latency.
2.To make our topology scalable as we have used 2 switches and if more computers are added then the switches will be able to connect upto 16 PCs. If the network gets bigger, we can add more switches to the router.
3.To maintain Quality of Service so that we can prioritize network traffic to ensure critical applications and services receive the necessary resources and bandwidth.
4.Also we aim to design the topology in a cost effective way.
## The acceptance criteria for our network are:
1.Network uptime: We expect our network to have 99% uptime.
2.The network should have low latency. We expect maximum latency of 200 ms while browsing internet and and maximum latency of 50 ms for internal device communication.
3.Bandwidth: There should be sufficient bandwidth throughout the network. The network should have atleast 1 mbps bandwidth throughout all the links. All the computers should be able to communicate within themselves and access internet.
4.Scalability: The network should be able to accommodate at least a 30% increase in the number of connected devices without significant degradation in performance.
5.QoS: Implement QoS policies to ensure that critical applications receive the necessary bandwidth and priority. At least in time of need network should be able to transmit till 2 mbps data.
Designing the topology: Here we will take the route as our core point and add different devices with it. As we are using 2 switches, so we will add them in two separate interfaces. Switch 1 will have 4 PCs connected to it naming PC1 to PC4. Switch 2 will be connected to other 3 PCs, PC5 to PC7. The computers will be communicating within themselves and outside internet as well. So, we need access of internet in the router. For that we will be using a cloud to the third interface of the router that will provide internet to the router.
Necessary hardware and software: To implement our network topology we need to have a computer where we will run and execute our network simulation. As we are performing the task in windows
machine, so we will be using Kali Linux VM to work with our network topology. Then as a simulation tool we will be using gns3 where our network devices will be configured.
## Simulation process:
We have added all the devices and appliances in gns3 as per our stated design above. We configured all the interfaces to the router with Ips, subnet masks. Then we configured all the PCs and assigned them separate IP addresses and their expected gateways. We also configured the routes using RIP, so that PCs can find their way to another PC with the routing table. Next, we configured the router with internet setup to the cloud interface. For configuring internet, we used DHCP. Then we assigned IP to all the PCs connected to the switches and assigned proper gateway to the router from the PCs. After setting up the topology we check the connectivity throughout the network.

<img width="1350" height="605" alt="image" src="https://github.com/user-attachments/assets/edbe35c7-6f13-46f4-b687-c4fd5a8ad767" />

Now let us check the uptime for our router.

<img width="686" height="131" alt="image" src="https://github.com/user-attachments/assets/c665aad2-5e94-4397-b0e9-7f3f6904f844" />

Let us see the uptime after working on the simulation for a long time.

<img width="660" height="76" alt="image" src="https://github.com/user-attachments/assets/eec460e5-28e8-488a-94ab-f629e25a6b39" />

So as we can see our network has been up all the time.
Now we will ping the router and all the PCs with different addresses within and outside the network(internet) and check the results.
We successfully pinged to google.com with a round-trip avg 68 ms and maximum of RRT 116 ms which is within our acceptance criteria. We also have shown the traceroute to google.com where we got response with the first hop only, that is through our internet cloud.

<img width="813" height="642" alt="image" src="https://github.com/user-attachments/assets/12aba3af-dd05-4d5d-a46e-8febfc69e3f5" />

Now let us try to ping to another url. This time we will ping to youtube.com. This time the domain name "youtube.com" was translated to its corresponding IP address using DNS servers 8.8.8.8, 8.8.4.4 (Google's DNS servers), and 192.168.239.2.

<img width="719" height="662" alt="image" src="https://github.com/user-attachments/assets/3f96d9ed-bca3-48a7-9d69-65ea7da4063b" />

Now we will send traffic to google.com from the router with different data size and repeat count and observe the response.
Here is the result with 5 icmp echos with 100 byte datagram size. Success rate was 100%.

<img width="648" height="233" alt="image" src="https://github.com/user-attachments/assets/ba0a4ed0-d718-4ff8-925d-f880fec7fd83" />

Here is the result with 100 icmp echos with 1000 byte datagram size. The maximum RRT increased than before.

<img width="651" height="244" alt="image" src="https://github.com/user-attachments/assets/43153a74-9dc9-48b5-bfc9-15ca9ee9e5ed" />

Here is the result with 1000 icmp echos with 1824 byte(maximum limit for the c7200 router that we have used) datagram size. The success rate reduced to 0/1000 that indicates the network’s failure to handle this size of data.

<img width="644" height="435" alt="image" src="https://github.com/user-attachments/assets/ca6a88e3-fd2b-4a63-925f-edea16aa8c9a" />

Now we will check the router’s connectivity to the PCs of 2 switches.
We assigned 1 mbps bandwidth to interface f1/0 and pinged to all the four PCs connected to the interface. For 2 PCs the success rate was 100% and for the other two it was 80%.

<img width="655" height="489" alt="image" src="https://github.com/user-attachments/assets/6d36ea6a-2416-470b-ab48-9ea8ee265fb2" />

We assigned the same bandwidth to the other interface and below are the results.

<img width="652" height="419" alt="image" src="https://github.com/user-attachments/assets/f27900c7-c97f-42a3-8d12-21974a01f15d" />

Now with mbps bandwidth we will check the connection among the PCs.
These are the results for pinging all 3 PCs connected to the same switch along with PC1. We can see the response was very quick.

<img width="657" height="377" alt="image" src="https://github.com/user-attachments/assets/a0c8e793-e0a6-4f23-be34-c8c7c4c1ed9f" />

Now let us check how it responses with the PCs connected to another switch.

<img width="660" height="346" alt="image" src="https://github.com/user-attachments/assets/ed4f76e4-3d4b-48f2-b001-b08bd44142c4" />

As we can see this time the latency has increased compared to previous data we have shown.
Let us see the path it took to reach PC5-PC7. As per the results below we can see the destination PCs were reached through 192.168.1.1 which is the router interface.

<img width="659" height="301" alt="image" src="https://github.com/user-attachments/assets/364adde2-5b4f-414d-88cb-7927c60a6fcc" />

Now let us check another connection from a switch 2 PC.

<img width="657" height="342" alt="image" src="https://github.com/user-attachments/assets/b36ef942-3dbc-48c4-bd0a-9e132b25451e" />

As earlier, the PC takes more time to reach the PC connected to switch 1 as it needs to reach it through the router.
Now we will see the internet accessibility in the PCs as the employees need to use internet resources for their work and to be able to use different web services. Here we are pinging to google.com with its IP address. As the trace response shows the PC2 hits the IP through f1/0 interface and then the internet cloud interface.

<img width="648" height="276" alt="image" src="https://github.com/user-attachments/assets/5951dfc0-2c0d-41e0-ac85-66857a194f6c" />

Now let us check the results for different traffic of data. We will see low, medium and high data traffic results.

At first let us send 5 UDP packets of size 100 byte to PC7 from PC2 .

<img width="656" height="468" alt="image" src="https://github.com/user-attachments/assets/29d50826-9e02-4f57-b3f5-ebdf5d99496c" />
As we can see the latency is varying from 14.760 ms to 142.931 ms.
Now we will check the same with increasing number of packets.

<img width="707" height="719" alt="image" src="https://github.com/user-attachments/assets/2706ca8f-2b35-4bed-966a-55f54346fbf5" />

Latency increased than before. And below remains the result for 500 packets.

<img width="795" height="755" alt="image" src="https://github.com/user-attachments/assets/c2786c72-2f7e-4cb4-bdba-7bb7d52e09b4" />

<img width="644" height="704" alt="image" src="https://github.com/user-attachments/assets/b118c2af-e704-494a-9c4d-4fa2bc9d10a6" />

However overall latency increased a little bit, but all the 500 packets were sent successfully.
Now while PC2 is sending packets to PC7, we tried pinging PC7 from PC5 at the same time and the result was like this.

<img width="641" height="138" alt="image" src="https://github.com/user-attachments/assets/b5d0c8a5-abd7-4ae1-bd9a-6958bf9876d9" />

We pinged the same after the 500 packet sending was completed.

<img width="560" height="127" alt="image" src="https://github.com/user-attachments/assets/e73c1631-c4a8-427c-a50f-f74ee4a52aa7" />

As we can see, when the network was busy , there were more delay in transmission. When it was free, the delay reduced again.
Here we try to send some TCP packets from the PC within the network.

<img width="646" height="792" alt="image" src="https://github.com/user-attachments/assets/44e0cd15-e05e-45ff-8fcc-3e55a141f73a" />

Now let us delete the connection between the 2 switches and see how this topology performs.

<img width="1162" height="594" alt="image" src="https://github.com/user-attachments/assets/cfed7b59-2302-4c53-9ed1-64313d691c0b" />

These are the result of pings from PC1 to PC5-PC7 in this network. The latency are almost near those of the previous topology. It is because they are communicating via the router only. So the link is not important to keep. So this is the best way we could design this topology.

<img width="663" height="428" alt="image" src="https://github.com/user-attachments/assets/b6c22308-b8ea-4c5b-b945-0eb629ec187e" />

Now let us design another topology where we will have only 1 switch and 1 router and all the 7 PCs will be connected to that 1 switch.

<img width="1256" height="606" alt="image" src="https://github.com/user-attachments/assets/7bf1552a-14a6-4fc9-acd8-53ff2ebfe531" />

Here we are pinging PC7 with google’s DNS server and with other PCs in the network to check internet connectivity and internal connectivity. This time the communication path is direct among the PCs.

<img width="656" height="422" alt="image" src="https://github.com/user-attachments/assets/5425c4da-3a57-401b-a61a-6cfb7f2b9b5b" />

These are the result of PC5 pinging to all 6 other PCs.

<img width="673" height="715" alt="image" src="https://github.com/user-attachments/assets/d46aabd7-a5ce-4206-9a44-c1ce0c1d326b" />

This time as all the PCs are connected to the same switch, so the latency is low. However the latency in browsing internet is almost like before.
Now let us check the results for different traffic of data. We will see low, medium and high data traffic results.
At first let us send 5 UDP packets of size 100 byte to PC7 from PC2 .

<img width="587" height="124" alt="image" src="https://github.com/user-attachments/assets/a7b7d361-df5d-4940-9bfa-db757d84d555" />

Clearly the transmission is faster than the previous topology.

Now let us increase the number of packets.

<img width="624" height="762" alt="image" src="https://github.com/user-attachments/assets/a91d8f1d-c6ed-4eb2-a50a-38b336d7fccb" />

We can see even with large number of packets, the transmission has been much faster than before.We can see improved faster transmission for tcp packets as well.

<img width="496" height="258" alt="image" src="https://github.com/user-attachments/assets/77753376-a0ed-4dad-b928-b5ad5ebe7c5f" />

Now let us try to ping PC7 simultaneously from PC2 and PC5

<img width="1217" height="745" alt="image" src="https://github.com/user-attachments/assets/9010a55c-dc17-4e79-86ae-89f11b7b2ab0" />

Even then the transmission speed is promising. Even when 4 PCs are using the internet simultaneously, the transmission delay is mostly within our acceptance criteria.

<img width="1221" height="723" alt="image" src="https://github.com/user-attachments/assets/56c9518f-a751-4415-acb8-11495bc4123c" />

Now let us check the uptime for our network.

<img width="690" height="90" alt="image" src="https://github.com/user-attachments/assets/32e70359-c673-418b-9514-fc9e133e32ba" />

Now let us ping all the PCs from the router.

<img width="661" height="640" alt="image" src="https://github.com/user-attachments/assets/bbe453ce-7f3a-413e-8a5f-9c1df9ff4f40" />

This time with 1 mbps bandwidth configured in the interface, we are able to gain 100% success rate for pinging all the PCs.

## Discussion and Conclusion:
We applied traffic shaping and traffic policy in our network to control heavy traffic. However, we performed the operations by assigning 1 mbps bandwith throughout our network as it was difficult to generate high bandwidth dataflow in gns3. While sending small size of data both topologies did well. With large number of data second topology performed better than first topology. Also, in terms of cost efficiency, the second topology is more cost effective as it uses only 1 switch. As the network is only for 7 people, so one switch serves the purpose well. Both networks had 100% uptime. The transmission within the computers were far more faster in the second topology than the first one as the computers were able to communicate directly without using router interface. Both the topologies are scalable. If more computers are added, more switches can be added to the network that will support many more other computers. In light of all these factors, I believe the second topology is a better option for our specific IT planning team.

<img width="941" height="395" alt="image" src="https://github.com/user-attachments/assets/58325275-4af3-4c0d-9bac-5f132ee46f46" />



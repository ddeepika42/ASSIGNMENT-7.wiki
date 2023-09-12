# PACKET TRACER
## Creating a Network
1) Attach 3 Routers - Connecting the Routers with Serial Cable.
2) Attaching 3 Switches - Connecting the Switches with Routers & Laptops with Copper Straight-Through Cable.
3) Attaching 2 End Devices per Network - Connecting the PCs and Server with the Switches with Copper Straight-Through Cable.
![Screenshot (45)](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/d1a486fc-a0c7-4091-8dee-1095b76bf492)

### 1) Using RIP protocol to enable the communications between all the systems.
 Router - 0 (Connection from Router-0 to Router-1, Router-2 (all other Routers))
![Screenshot (46)](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/2af3de1d-b7ec-4fa3-96cf-62826d5040dfRouter - 1 (Connection from Router-1 to  

Router - 1 (Connection from Router-1 to Router-0, Router-2 (all other Routers))
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/f5774fd5-f28c-4ce6-b770-337479901d2b)

Router - 2 (Connection from Router-2 to Router-0, Router-1 (all other Routers))
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/76cdf5a0-b9af-4e1f-bad9-1af9b5d864bf)

## Realtime stimulation
PC1 to switch
switch to router
router to router
router to switch
switch to PC3
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/500ecf63-82c5-469a-81df-22721529e9a0)

### Using ACL to Block the traffic from one whole network to an individual host in the other network(B).

### At Router0, where the packets enter through 12.1.1.1, should be Blocked.

Network --------/(packet should not communicate)--------> Network
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/affc06b0-a5dd-478e-904a-7ce5cfa105f0)

Network --------(packet should be received)---------> Network
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/156a1317-77cd-4d30-b529-993b565ba3fb)

The Packets of Network (192.168.2.0) should be Blocked which are going to get received by Host (B1) (192.168.1.11) :

access-list 110 deny ip 192.168.2.0 0.0.0.255 host 192.168.1.11
![Screenshot (51)](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/970d5596-9529-4344-8a54-e2d22fb43680)

But, the Host should receive Packets from the Network

Have to Permit access from Network to Host

access-list 110 permit ip any any (permitting/allowing access for IP traffic from both the Source and the Destination)
interface serial 0/1/0 ( for entering into the configuration mode for a specific serial interface)
ip access-group 110 in ( The keyword "in" specifies that the ACL should be applied to incoming traffic on the interface.)

![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/daf799af-e4ed-42db-814d-5e209e97e3a5)
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/505f9be5-f682-485a-b5ff-649c3d612b77)
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/8754bef1-d87d-4ec9-bdf0-6937feb143f6)
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/33b38d64-d2d4-4b1a-bcf8-6a73033da949)
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/1563d5e8-337d-4ab6-b0ab-9c024cb55c81)
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/f8146f7a-92b3-4c80-b82d-b50f60ad757d)
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/fc45f6a1-6040-4c88-8170-aafb45dd7d85)

### Configuring telnet connection on any one of the routers. After this configuration, all systems should be able to take telnet of that router.
Setting a Telnet password to control access. (This password will be required when connecting to the router via Telnet.)
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/d65fc311-79fa-441d-b00e-b01e8f10714b)

Now all the Systems can take Telnet of that Router
![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/65dd07a2-4ff5-456d-ac60-0260111b6e19)

### Create an ACL rule to block any one network from accessing only the telnet protocol of that router. But all other devices from other networks should be able to take telnet after this rule.

![image](https://github.com/ddeepika42/ASSIGNMENT-7/assets/59677495/aa7bc629-9970-477d-a354-2ba94e6ba6ef)

Now trying from another Router0 to the same router which got blocked : (Now it Works from this Router )
Now trying from another Router3 to the same router which got blocked : (Now it Works from this Router )











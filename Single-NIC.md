## Topology
![High-level Design](https://user-images.githubusercontent.com/1628412/54085919-07b1fc00-438f-11e9-8a16-7c2bfc41d8bb.png)

## Deployment

 1. Choose your flavor of BIG-IP from the Azure marketplace and deploy it normally using the deployment wizard. 
 
 2. Create an Azure load balancer with the following settings:
 >* A public frontend IP configuration for the web service (1.1.1.1 for example),
>* a backend pool with the BIG-IP self ip (10.4.2.10) as a member,
>* a TCP health probe at port 694,
>* a load balancing rule with the above, at port 80 with floating ip enabled.

 3. Create a virtual server on the BIG-IP listening on its self ip. Its state will indicate to the the Azure load balancer that the device is active.

>`create ltm virtual _cloud_lb_probe_listener_ destination 10.4.2.10:694 source 168.63.129.16/32 ip-protocol tcp`

 4. At this point, the F5 is ready to serve your public web services. Create virtual servers with the same address as the public frontend ip (1.1.1.1) of the Azure load balancer. Assign the web servers as a pool and the BIG-IP should respond accordingly.
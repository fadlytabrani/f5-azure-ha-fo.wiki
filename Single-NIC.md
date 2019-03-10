![](https://user-images.githubusercontent.com/1628412/54085919-07b1fc00-438f-11e9-8a16-7c2bfc41d8bb.png)

Choose your flavor of F5 BIG-IP from the Azure marketplace and deploy it normally using the deployment wizard. 

Create an Azure load balancer with the following settings:
* A public frontend IP configuration (1.1.1.1 as for example),
* a backend pool with the F5 Self IP (10.4.2.10) as a member,
* a TCP health probe at port 694,
* a load balancing rule with the above pool and probe, frontend and backend at port 80, with floating ip enabled.


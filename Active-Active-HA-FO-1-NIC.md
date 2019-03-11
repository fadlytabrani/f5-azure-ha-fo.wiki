## Topology
![Topology](https://user-images.githubusercontent.com/1628412/54095065-eb46ab80-43f0-11e9-886d-c08d1aacd956.png)
This is a progression from [Active Standby HA FO 1 NIC](https://github.com/fadlytabrani/f5-azure-ha-fo/wiki/Active-Standby-HA-FO-1-NIC). There are no changes to the topology, just configuration settings.

## Deployment
Modify the virtual address(1.1.1.1) object disable ARP and enable spanning.

![Enable spanning](https://user-images.githubusercontent.com/1628412/54117796-55853d80-443d-11e9-993b-321974dae76a.png)

This instructs all members of the failover group to listen on that VIP, even on standby. At this point, if you have 2 devices, only the active device will respond as it is still in standby state; the _cloud_lb_probe_listener_ virtual server is still indicating to the upstream Azure load balancer that it is in standby. Traffic groups will used to change this behaviour.

Create a traffic group for each of the devices in the failover group. Assign each device as the preferred device in failover order of their respective traffic groups. The screenshot below shows how the assignment should take place. 

![Assign traffic groups](https://user-images.githubusercontent.com/1628412/54118376-9df12b00-443e-11e9-91f9-778813cd0c99.png)

To explain further, the following are sample settings configured for a 3 device cluster. 

| Traffic Group | Preferred Order |
| ------------- | ------------- |
| traffic-group-1  | bigip0.azurelabs  |
| traffic-group-2  | bigip1.azurelabs  |
| traffic-group-3  | bigip2.azurelabs  |

Once you have assigned the traffic groups, all the BIG-IP devices in the device group will transition to an active state. The upstream Azure load balancer will now route packets to every BIG-IP device in the group in a round-robin fashion. This is now a good time to re-configure the Azure load balancer with persistence settings. 

## How Does it Work?
TODO

## Where Do You Go From Here?
TODO
# LAB 2
## Step-by-step documentation 
I created a resource group in the West US 2 region. 
![resource_group](/images/CST8912_overview.png)
Then i created the VNets :
- cst8912_vnet0 with address space 10.0.0.0/16 in the West US 2 region
![vnet0_overview](/images/VNet0_overview.png)
- cst8912_vnet1 with address space 10.1.0.0/16 in the West US 2 region
![vnet1_overview](/images/VNet1%20Overview.png)
- cst8912_vnet2 with address space 10.2.0.0/16 in the East US 2 region
![vnet2_overview](/images/VNet2%20Overview.png)

I added the peering :
- cst8912_vnet0 to cst8912_vnet1 named "cst8912_vnet0_to_cst8912_vnet1"
![vnet0tovnet1](/images/VNet0toVNet1.png)
- cst8912_vnet0 to cst8912_vnet2 named "cst8912_vnet1_to_cst8912_vnet2"
![vnet0tovnet2](/images/VNet0toVNet2.png)
- cst8912_vnet1 to cst8912_vnet2 named "cst8912_vnet1_to_cst8912_vnet2"
![vnet1tovnet2](/images/VNet1toVNet2.png)

I finally created the Virtual machines:
- VM0 in cst8912_vnet0 with private IP 10.0.0.4 in the West US 2 region 
![vm0](/images/VM0_overview.png)
- VM1 in cst8912_vnet1 with private IP 10.1.0.4 in the West US 2 region
![vm1](/images/VM1_overview.png)
- VM2 in cst8912_vnet2 with private IP 10.2.0.4 in the East US 2 region
![vm2](/images/VM2_overview.png)

## Verification of connectivity
- Connection from VM0 to VM1
![vm0topingvm1](/images/VM0toVM1.png)
- Connection from VM0 to VM2
![vm0topingvm2](/images/VM0toVM2.png)
- Connection from VM1 to VM2   
![vm1topingvm2](/images/VM1toVM2.png)

## Why VNet peering is important
VNet peering  allows connectivity between virtual networks in Azure by enabling resources in different VNets to communicate with each other like they are in the same network.

## How private IP communication was established
Private ip communication is allowed by the VNet peering. VNets are configured using their private IP address. Peering them allows virtual machines to communicate.

## Benefits of global peering
it improves performance by reducing latency and allowing speed connection between many region. It also enhances security by keeping traffic within the Azure backbone network, reducing exposure to the public internet and potential threats.
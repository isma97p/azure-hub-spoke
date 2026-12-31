# Hub & Spoke Architecture on Azure

A web application deployed on Azure with a hub and spoke network. Azure Firewall is the single entry point, the internal API is load balanced, and the database sits in its own isolated network.

![Architecture diagram](https://github.com/user-attachments/assets/7ef37d94-47d8-4783-97e0-cb7c64d1004e)

## Network design

| Network | Address space | Purpose |
|---|---|---|
| Hub | 10.0.0.0/16 | Azure Firewall, web server and bastion host |
| Spoke 1 | 172.16.0.0/16 | Internal load balancer and two API servers |
| Spoke 2 | 192.168.0.0/16 | MySQL database |

## How it works

- **Client access:** HTTP traffic reaches the firewall, which forwards it to the web server through DNAT.
- **Admin access:** RDP is only allowed from the administrator's IP address, through the firewall to the bastion host.
- **API:** the web server, with Nginx as a reverse proxy, sends requests to the load balancer, which shares them between two API servers running in Docker.
- **Database:** traffic between the two spokes always goes through the hub, using custom route tables.
- **Segmentation:** each tier has its own network and application security groups.

## Results

### Web application

![Web application home page](https://github.com/user-attachments/assets/810d71c8-cc63-435f-aa1b-daeba2ff4b33)

### Database query through the internal API

![Database query result](https://github.com/user-attachments/assets/54a3dff2-bc40-4f7b-8eaa-ba393334e01a)

### Load balancing

The same request is answered by a different API server each time.

![Request answered by the first API server](https://github.com/user-attachments/assets/79b23e06-49c5-417b-8f71-76d9d12ad745)

![Request answered by the second API server](https://github.com/user-attachments/assets/c390d918-0645-46a7-9563-2aa50aa92ef6)

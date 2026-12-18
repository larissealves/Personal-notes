Link: https://www.skills.google/paths/36

- lan: local network - builds
- wan: wide area network - areas 
internet: wan + lan

------------------------
IP address is represented by 8 binary bits. So a typical IPV4 address is 32-bits long.
The number at the end of the range determines how many bits will be static or frozen.

----------------------

Since 2004 Google has a quality private network connects regional locations to more 100 global networks points of close to users

Google Cloud also uses state-of-the-art software-defined networking and distributed systems technologies to host and deliver services around the world.


-* DNS:* the clients or end users performs a domain name system lookup

- *Cloud delivery networks - cdn* are used to cache content closer to the users to improve application performance

- user quequest a page -->  cdn option was selected when load balancing was configured for the closest cdn location. For a page that cdn doesnt have, it will call a cloud load balancing that will pick a appropriate frontend server to serve the request and return to the usar page

user request ->  cdn ------> (no page) ----> cloud load balancing
                  |                                 |
                  |                                 |
                  has page                          request from server 
                  |
                  |
                  view for cache

> Instances are deployed in regional subnetworks, however the policy (firewall, routing, and so on), and access through VPN, are configured at the global network level.

> é um recurso de servidor fornecido por serviços de nuvem de terceiros:  servidor virtual, um contêiner, um processo ou um ambiente de banco de dados — com estado e ciclo de vida próprios

> The subnetworks are configured so that the frontend subnet cannot talk directly to the data center or colocation facility.

# Virtual private cloud  - vpcs
> A Virtual Private Cloud (VPC) is composed of subnetworks, or subnets, and each subnet must be configured with a private IP CIDR address.

is a secure, individual and private cloud computing model hosted within apublic cloud

On a vpc costumres can run code, store data, host websites and do anything else they could. 

this is hosted remotely by a public cloud provider

This means that VPCs combine the scalability and convenience of public cloud computing with the data isolation of private cloud computing.

This includes tasks such as:
-  segmenting networks, 
- using firewall rules to restrict access to instances, and 
- creating static routes to forward traffic to specific destinations.
can also have subnets, which is a segmented piece of the larger network, in any Google Cloud region worldwide.

> This architecture makes it easy to define network layouts with global scope.



#  auto mode VPC network
Due to its limited flexibility, an auto mode VPC network is better suited to isolated use cases, such as proof of concepts, and testing. 

> When an auto mode VPC network is created, one subnet from each region is automatically created within. The automatically created subnets use a set of predefined IP ranges and default firewall rules can be applied.


In addition to the automatically created subnets, you can add more subnets manually to auto mode VPC

When you expand the IP range in an auto mode VPC network, the broadest prefix you can use is /16. Any prefix broader than /16 would conflict with the primary IP ranges of other automatically created subnets.

# custom mode network .
custom mode network does not automatically create subnets. This type of network provides you with complete control over its subnets and IP ranges.

You decide which subnets to create, in regions you choose, and using IP ranges you specify.

#  basics of public and internal IP addresses
> CIDR (Classless Inter-Domain Routing): é o padrão usado para definir e alocar blocos de endereços IP (IPv4 ou IPv6) em redes VPC, sub-redes e serviços, usando a notação com barra (ex.: 10.0.0.0/24)

A Virtual Private Cloud (VPC) is composed of subnetworks, or subnets, and each subnet must be configured with a private IP CIDR address.

The CIDR range will determine what internal IP addresses will be used by virtual machines in the subnet.

Internal IP addresses are only used for communication within the VPC and cannot be routed to the internet.

The number at the end of the IP addresses range determines how many bits will be static or frozen.
This number determines how many IP addresses are available with a CIDR address.

Public, or external IP addresses can be ephemeral or reserved. hey are assigned from a pool of IP addresses associated with the region

- Public IP address: Public IP addresses are internet routable. In Google Cloud, external IPv4 and IPv6 addresses are always public IP addresses.
You can also use public IPv4 addresses as internal addresses when you configure the primary or secondary IPv4 address range of a subnet in your VPC network. These addresses are referred to as privately used public IP addresses.

- External IP address: External IP addresses are publicly advertised, meaning they are reachable by any host on the internet. External IP addresses must be publicly routable IP addresses. Resources with external IP addresses can communicate with the public internet. External IPv4 addresses for resources can be provided by Google Cloud, or you can bring your own IP (BYOIP) addresses to Google Cloud

#  Google’s network architecture.

Google cloud vpc: comprehensive network capabilities and infrastructure
    is a comprehensive set of networking capabilities and infrastructure that’s managed by Google. 
    With Virtual Private Cloud, you can connect your Google Cloud resources in a Virtual Private Cloud
    and isolate them from each other for purposes of security, compliance, and development versus test versus production.
- cloud load balancing:  provides high performance, scalable load balancing for Google Cloud to ensure consistent performance for users.
- cloud cdn: content delivery network that serves content to end users with low latency, low cost content delivery
- cloud interconect: fast, high avaliability interconect. lets you connect your own infrastructure to Google’s network edge with enterprise-grade connections.
- cloud dns: translates requests for domain names into IP addresses. highly available  global dns network 

> A region is a specific geographical location where you can run your resources.

> Points of presence, or PoPs, are represented by the dark gray dots. The PoPs are where the Google network is connected to the rest of the internet.

By operating an extensive global network of interconnection points, Google Cloud can bring its traffic closer to its peers, which reduces costs and provides users with a better experience.

# routes and how firewall rules
Much like physical networks, VPCs have routing tables.
routing table is a data table of router locations and their IP addresses, stored in the memory of a router or a network host.
It lists the routes to particular network destinations, and sometimes, a metric value (number needed to get to that address)

> VPC routing tables are built-in, so you don’t have to provision or manage a router.

> VPC routing tables are built-in, so you don’t have to provision or manage a router.
you retain full control over the security policy by defining rules for both ingress (incoming) and egress (outgoing) traffic.

# VPN 
Google *vpns* can connect toothers networks. 
IPsec VPN protocol
    Creates a vpn "tunnel" connection 
    use cloud router to make the connection dynamuc 
    obs: lets others networks and google vpc exchange information over the vpn using the border protocal is unsafe because of security concerns or badwidth reliability

Direct Peering, Carrier Peering
    put a router in the same public datacenter as google point of presence (pop)
    use a router to exchange traffic between networks
    connects to more than 100 google pop around the world

Dedicated interconection 
    good for getting the highest uptimes for interconnection
    allows for one or more direct, private connections to google
    can be covered by up 99% sla 
    can be backed up by vpn for even greater reliability

Partner interconnect
    Partner Interconnect, which provides connectivity between an on-premises network and a VPC network through a supported service provider.
    A Partner Interconnect connection is useful if a data center is in a physical location that can't reach a Dedicated Interconnect colocation facility, or if the data needs doesn’t warrant an entire 10 Gbps connection. Depending on availability needs, Partner Interconnect can be configured to support mission-critical services or applications that can tolerate some downtime.

#  load balancing options available with Google Cloud
The job of a load balancer is to distribute user traffic across multiple instances of an application. By spreading the load, load balancing reduces the risk that applications experience performance issues.

You can put Cloud Load Balancing in front of all of your traffic: HTTP(S), other TCP and SSL traffic, and UDP traffic too.

Application Load Balancers and Network Load Balancers are two primary types of load balancers offered by Google Cloud, each designed for specific use cases.

layer 7
Application Load Balancers operate at the application layer (Layer 7) of the OSI model - They are ideal for applications that require load balancing based on HTTP(S) headers, cookies, or URL paths.
Application Load Balancers provide features like SSL/TLS termination, session affinity, and content-based routing.

Layer 4 
Application Load Balancers provide features like SSL/TLS termination, session affinity, and content-based routing.
They are suitable for load balancing based on IP addresses and ports.
Network Load Balancers are often used for TCP and UDP traffic, as well as for scenarios where low latency and high throughput are critical.

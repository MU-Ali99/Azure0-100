Virtualization \& Networking Basics

* Hypervisor: The underlying software layer that creates, runs, and manages virtual machines on a physical computer.
* Redis: A super-fast, in-memory database mainly used as a cache to speed up application performance.
* VNET (Virtual Network): A secure, isolated private network you create in the cloud to let your resources talk to each other.
* Subnets: Splitting a large virtual network (VNET) into smaller, organized, and manageable sections.
* CIDR (Classless Inter-Domain Routing): A standard system of numbering used to allocate and define a range of IP addresses for a network.
* Nested VNET: An advanced setup where you create or run a virtual network inside another virtual network.



Network Security \& Routing

* NSG - network security group (for subnet): A basic virtual firewall used to allow or block traffic going into or out of a specific subnet.
* ASG - increases capability of NSG (more precise): A tool that groups virtual machines together so you can apply NSG rules to them cleanly by name instead of managing individual IP addresses.
* NSG + ASG: Combining both tools to build highly precise security rules for specific applications inside your network.
* Route table: A set of network rules that determines exactly where internet and server traffic should be directed.
* System routes: The default, automatic network paths created by Azure to handle traffic between subnets and the internet out of the box.



Traffic Management \& DNS

* App gateway - subnet (load balancer): A smart load balancer that routes web traffic based on the specific URL or path a user is visiting.
* DNS (google.com): The internet's phonebook that translates human-readable web addresses into numeric IP addresses that computers understand.
* Azure DNS: A hosting service provided by Azure to manage and resolve your website domain names securely.
* ISP DNS: The basic domain name resolution service provided automatically by your local internet service provider.
* Azure firewall: A high-level, fully managed intelligent security system that protects your entire virtual network from cyber threats.
* DNS records: The actual mapping files stored on a DNS server that connect a domain name to its correct IP address.
* App gateway subnet (L7): A dedicated subnet for the Application Gateway, operating at Layer 7 (Application layer) to read web traffic details like URLs.
* Load balancer (L4): A basic load balancer operating at Layer 4 (Transport layer) that routes traffic strictly based on IP addresses and port numbers.



Advanced Connectivity

* VNET Peering: Directly connecting two separate virtual networks so resources in both can talk to each other seamlessly.
* VNET Gateway: A specific virtual appliance used to securely send encrypted traffic between Azure networks and on-premises locations.
* VPN Gateway: A specific type of VNET gateway used to send encrypted internet traffic between an on-premises building and an Azure network.


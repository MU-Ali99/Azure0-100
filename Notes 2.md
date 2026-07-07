###### Azure Core Concepts \& Services

* Proximity to users: Placing your cloud resources physically close to your customers to reduce lag and speed up loading times.
* Compliance requirements: Meeting legal and regulatory standards for where and how your data is handled.
* High availability needs: Designing your system so it stays up and running almost 100% of the time.
* Disaster recovery planning: A backup plan to restore your data and systems quickly if a major outage or catastrophe happens.



###### Cloud Service Models

* IaaS (Infrastructure as a Service): Renting basic raw hardware (like servers and storage) and managing the OS and software yourself

&#x20;    Example: Creating a blank virtual machine in the cloud and installing your own operating system on it.

* PaaS (Platform as a Service): Renting a pre-configured platform where the provider manages the hardware and OS, so you only focus on your code.

&#x20;    Example: Uploading a web app directly to Azure App Services without worrying about updating the underlying server.

* SaaS (Software as a Service): Using a fully completed, ready-to-use application over the internet managed entirely by the provider.  
Example: Using Microsoft 365, Gmail, or Netflix.



###### Azure Management \& Security

* Azure resources: Any individual manageable item or service available in Azure, such as a virtual machine, database, or virtual network.
* Resource groups: A virtual container or folder used to group and organize related Azure resources for easier management.
* Lifecycle management: Managing resources from the moment they are created, through updates, until they are deleted.
* Resource organization: Keeping your cloud clean by grouping and tagging resources so you know what belongs to which project or team.
* Role-Based Access Control (RBAC): Granting specific permissions to users based on their job role so they only access what they need.

&#x20;    Example: Giving a developer permission to stop a virtual machine, but not the right to delete it.

* Azure Resource Manager (ARM): The central management service that allows you to create, update, and delete resources in your Azure account.
* NSG (Network Security Group): A basic virtual firewall that filters inbound and outbound internet traffic to your cloud resources.
* ASG (Application Security Group): A feature that lets you group virtual machines together and configure network security policies based on those groups.



###### Data Residency

* Data residency: The physical, geographical location where an organization's data is legally required to be stored and processed.


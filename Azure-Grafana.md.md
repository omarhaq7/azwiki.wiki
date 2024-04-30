## Authentication
https://learn.microsoft.com/en-us/azure/managed-grafana/how-to-authentication-permissions?tabs=azure-portal

## Private Connectivity
https://learn.microsoft.com/en-us/azure/managed-grafana/how-to-connect-to-data-source-privately
https://grafana.com/docs/grafana-cloud/send-data/azure-privatelink/configure-privatelink/

### Purpose of sso.<region>.privatelink.grafana.azure.com
* Single Sign-On (SSO) Services: This DNS name typically corresponds to the SSO service that Grafana uses for authentication. This might involve integration with Azure Active Directory or other identity providers configured in your Azure environment. Since it's an SSO endpoint, it facilitates user authentication across all Grafana instances in the region.
* Regional Endpoint: This is a regional rather than an instance-specific endpoint. It serves all the Managed Grafana instances within the East US region. This approach means that Azure handles authentication at a regional level, providing a single, unified gateway for SSO processes, improving performance and simplifying the management of identity services.

## Field Notes
### When creating a private endpoint for a Managed Grafana instance, there is a second DNS name required that does not appear to be unique to this instance (in my case, it's [sso.eus.privatelink.grafana.azure.com](http://sso.eus.privatelink.grafana.azure.com/)).  Since you can see that this is a single DNS name for the entire eastus region, how do we create multiple Managed Grafana instances with private endpoints that are all going to have different private IP addresses?

* The SSO endpoint (e.g. sso.weu.[privatelink.grafana.azure.com](http://privatelink.grafana.azure.com/)) is a little bit special. It is the login endpoint. Like the AAD login website of ‘https://login.microsoftonline.com/’. This global endpoint does not distinguish between different Azure Managed Grafana (AMG) instances. It is the same for all Grafana instances in the same region. No matter which private endpoint the SSO traffic is going through, we (at the hosting service side) would all allow it. Just like the AAD login url is the same shared by all different AMG instances.

* Azure Managed Grafana hosting service would ensure the per AMG instance specific traffic (like dashboard, data source querying data) is only going through the specific private endpoint. Like AMG1’s private endpoint (e.g. [grafana1-XXXXXX.weu.privatelink.grafana.azure.com](http://grafana1-xxxxxx.weu.privatelink.grafana.azure.com/)) traffic would not go through AMG2’s private endpoint (e.g. [grafana2-XXXXXX.weu.privatelink.grafana.azure.com](http://grafana2-xxxxxx.weu.privatelink.grafana.azure.com/)). We would authenticate the network traffic source at the hosting service side and block the traffic from another different private endpoint source or public network.

* For your own [customer] setup, you can be sharing only one private DNS zone for multiple AMG instances. Your private DNS zone of [privatelink.grafana.azure.com](http://privatelink.grafana.azure.com/) may looks like this:
[privatelink.grafana.azure.com](http://privatelink.grafana.azure.com/)
 
Name
 Type
 Value
   grafana1-XXXXXX.weu
 A
 10.0.0.4
   grafana2-XXXXXX.weu
 A
 10.0.0.5
   grafana3-XXXXXX.weu
 A
 10.0.0.6
   sso.weu
 A
 10.0.0.6

* As an example, if you have three AMG instances, for all the three AMG instances (namely grafana1, grafana2 and grafana3), all the login traffic will be going through the same private endpoint private IP of 10.0.0.6. Even all those three instances have the public network disabled, the SSO login traffic will still goes through. You can even keep using public endpoint for this SSO traffic while using private endpoint for other traffic.

* One caveat is that if you are using the private endpoint's Private DNS integration (see the picture below), when you are deleting the private endpoint, the related DNS records will also be deleted automatically. e.g. for the above example if you delete the private endpoint of AMG3 with the private IP of 10.0.0.6, the DNS record of grafana3-XXXXXX.weu and sso.weu will also be deleted. Then AMG1 and AMG2's AAD SSO login will be routed to the public endpoint. The Azure hosting service will not block this public endpoint traffic for SSO. So, it should still work. However, if you really want to remove public network for the AAD SSO, you can manual add back another DNS record in the private DNS zone, e.g. pointing sso.weu to 10.0.0.4.

![image](https://github.com/omarhaq7/azwiki/assets/116299060/a8c0a358-9b0d-4e71-9e89-128b7555a2ab)

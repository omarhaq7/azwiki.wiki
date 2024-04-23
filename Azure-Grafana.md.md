## Authentication
https://learn.microsoft.com/en-us/azure/managed-grafana/how-to-authentication-permissions?tabs=azure-portal

## Private Connectivity
https://learn.microsoft.com/en-us/azure/managed-grafana/how-to-connect-to-data-source-privately
https://grafana.com/docs/grafana-cloud/send-data/azure-privatelink/configure-privatelink/

### Purpose of sso.<region>.privatelink.grafana.azure.com
* Single Sign-On (SSO) Services: This DNS name typically corresponds to the SSO service that Grafana uses for authentication. This might involve integration with Azure Active Directory or other identity providers configured in your Azure environment. Since it's an SSO endpoint, it facilitates user authentication across all Grafana instances in the region.
* Regional Endpoint: This is a regional rather than an instance-specific endpoint. It serves all the Managed Grafana instances within the East US region. This approach means that Azure handles authentication at a regional level, providing a single, unified gateway for SSO processes, improving performance and simplifying the management of identity services.
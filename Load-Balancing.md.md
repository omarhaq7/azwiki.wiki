# Azure Front Door

## General Info
* https://learn.microsoft.com/en-us/azure/frontdoor/scenarios
* https://techcommunity.microsoft.com/t5/apps-on-azure-blog/a-b-testing-session-affinity-amp-regional-rules-for-multi-region/ba-p/4088901
* [Introduction to Azure Front Door](https://learn.microsoft.com/en-us/training/modules/intro-to-azure-front-door/)

**APIM Integration**
* [Connect Azure Front Door Premium to an Azure API Management with Private Link](https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/how-to-enable-private-link-apim?pivots=front-door-ps)
* [Configure Front Door Standard/Premium in front of Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/front-door-api-management)
* [Integrate Azure Front Door with Azure API Management](https://techcommunity.microsoft.com/blog/azurepaasblog/integrate-azure-front-door-with-azure-api-management/2654925)

**Best Practices and Well-Architected**
* [Best practices for Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/best-practices)
* [Azure Well-Architected Framework perspective on Azure Front Door](https://learn.microsoft.com/en-us/azure/well-architected/service-guides/azure-front-door)

**Multitenant Architectures**
* [Use Azure Front Door in a multitenant solution](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/service/front-door)

**Protocol Support**
* [Azure Front Door WebSocket (preview)](https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/websocket)

## Rulesets & Routing
* https://learn.microsoft.com/en-us/azure/frontdoor/front-door-routing-architecture?pivots=front-door-standard-premium
* https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/how-to-configure-rule-set

**Routing Methods to Ogrin**
* [Traffic routing methods to origin](https://learn.microsoft.com/en-us/azure/frontdoor/routing-methods)

## Logs, Metrics & Analytics
* [Configure Azure Front Door logs](https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/how-to-logs)
* https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/how-to-reports?tabs=traffic-by-domain#how-to-access-reports
* https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/how-to-reports?tabs=traffic-by-domain

**Useful Kusto Queries for AFD**
* [Useful Kusto Queries for Azure Frontdoor WAF Logs](https://mikestephenson.me/2021/11/26/useful-kusto-queries-for-azure-frontdoor-waf-logs/)

**Metrics in AFD**
* [Metrics](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-diagnostics?pivot=front-door-standard-premium&pivots=front-door-standard-premium#metrics)

## WAF
**General Docs**
* [Web Application Firewall documentation](https://learn.microsoft.com/en-us/azure/web-application-firewall/)
* https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-geo-filtering
* https://techcommunity.microsoft.com/t5/azure-network-security-blog/a-closer-look-at-azure-waf-s-data-masking-capabilities-for-azure/ba-p/4167558
* [Configure web application firewall exclusion lists](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-exclusion-configure?pivots=portal)

**Deep dive into AFD WAF**
* [Getting Started with Azure WAF REST API for Azure Front Door: A Step-by-Step Guide](https://techcommunity.microsoft.com/t5/azure-network-security-blog/getting-started-with-azure-waf-rest-api-for-azure-front-door-a/ba-p/4222832)

**WAF Logs**
* [WAF logs](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-monitor?pivots=front-door-standard-premium#waf-logs)

**Tuning Guide**
* [Tune Azure Web Application Firewall for Azure Front Door](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-tuning?pivots=front-door-standard-premium)

**Anomaly Scoring**
* [Anomaly scoring](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-drs?tabs=drs21#anomaly-scoring-mode)
* [Managed Rule Set on Azure WAF for Front Door Premium & Anomaly Scoring Deep Dive](https://techcommunity.microsoft.com/t5/azure-network-security-blog/new-managed-rule-set-on-azure-waf-for-front-door-premium/ba-p/2628959#:~:text=Anomaly%20Scoring%20Mode%20Previous%20versions%20of%20the%20managed,or%20redirect%29%20and%20no%20further%20rules%20are%20processed.)

**WAF FAQs**
* [Frequently asked questions for Azure Web Application Firewall on Azure Front Door Service](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-faq#what-content-types-does-waf-support-)

**Core Ruleset Source Code**
* [Core Ruleset](https://github.com/coreruleset/coreruleset/tree/main/rules)

## Well-Architected & Best practices
* https://learn.microsoft.com/en-us/azure/frontdoor/best-practices
* https://learn.microsoft.com/en-us/azure/well-architected/service-guides/azure-front-door

## Billing
https://learn.microsoft.com/en-us/azure/frontdoor/billing
https://learn.microsoft.com/en-us/azure/frontdoor/understanding-pricing

***

# Application Gateway
## General
* [Azure Application Gateway v2 Basic SKU](https://azure.microsoft.com/en-gb/updates/public-preview-azure-application-gateway-v2-basic-sku/)

**Infra Configuration**
* [https://learn.microsoft.com/en-us/azure/application-gateway/configuration-infrastructure](Application Gateway infrastructure configuration)



## Security
**Certficates**
* [Generate an Azure Application Gateway self-signed certificate with a custom root CA](https://learn.microsoft.com/en-us/azure/application-gateway/self-signed-certificates)

**TLS/SSL**
* [Overview of TLS termination and end to end TLS with Application Gateway](https://learn.microsoft.com/en-us/azure/application-gateway/ssl-overview#end-to-end-tls-encryption)
* [Configure listener-specific SSL policies on Application Gateway through portal](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-configure-listener-specific-ssl-policy)

## Networking
**Private Connectivity**
* [Private Application Gateway deployment](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-private-deployment?tabs=portal)

##Routing
* [Application Gateway multi-site hosting](https://learn.microsoft.com/en-us/azure/application-gateway/multiple-site-overview)
* [URL Path Based Routing overview](https://learn.microsoft.com/en-us/azure/application-gateway/url-route-overview)

**Advanced Routing Capabilities**
* [Advanced routing capabilities using Application Gateway Rewrite Rules](https://techcommunity.microsoft.com/t5/azure-networking-blog/advanced-routing-capabilities-using-application-gateway-rewrite/ba-p/4098115)
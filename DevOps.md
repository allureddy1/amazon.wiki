# HP Fulfillment Service

## Infrastructure

The Fulfillment microservice runs on Tropos infrastructure (Stratus) using an additional integration AWS accounts to provide extra resources like database, etc. The ApiGee proxy is also used to provide external access for a specific Fulfillment service endpoint.

**Infrastructure Inventory:**
|  |  | 
------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Tropos | https://portal.tropos-rnd.com/projects/stratus/services/returns
-- | --
Git Repository (Terraform/Terragrunt) | https://github.azc.ext.hp.com/stratus/stratus-returns-devops
Pipeline (dev) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=15010
Pipeline (pie) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=15878
Pipeline (stg) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=19103
Database (dev) | stratus-returns-dev
Database (pie) | stratus-returns-pie
Database (stg) | stratus-returns-stg
Database Credentials |  
ApiGee Proxy | https://hp.apigee.com/platform/hpcorp-volga/proxies/FulfillmentAPIs/overview/19
ApiGee Repository | https://github.azc.ext.hp.com/stratus/stratus-apigee/tree/master/api-proxies/ReturnsAPIs
ApiGee Pipeline | https://dev.azure.com/hpcodeway/Stratus/\_build?definitionId=1235

**Service Inventory:**

|  |  |
-------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Git   Repository | https://github.azc.ext.hp.com/stratus/returns
-- | --
Git E2E Repository | https://github.azc.ext.hp.com/stratus/returns-promotion-e2e
Pipeline (dev) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=16336
Pipeline (pie) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=15011
Pipeline Promotion (stg) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=15882
Health Endpoint (dev) | https://stratus-dev.tropos-rnd.com/returns/actuator/ping
Health Endpoint (pie) | https://stratus-pie.tropos-rnd.com/returns/actuator/ping
Health Endpoint (stg) | https://stratus-stg.tropos-rnd.com/returns/actuator/ping
ApiGee Endpoint (dev) |  
ApiGee Endpoint (pie) |  
ApiGee Endpoint (stg) |  
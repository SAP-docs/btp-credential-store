<!-- loio02e8f7d1016740b8adf68690f36df142 -->

# What Is SAP Credential Store?

Store and retrieve credentials such as passwords, keys and keyrings. 

SAP Credential Store service provides a repository for passwords, keys and keyrings for applications that are running on SAP BTP. It enables the applications to retrieve credentials and use them for authentication to external services, or to perform cryptographic operations and TLS communication. SAP Credential Store is exposed to the applications via a REST API.



<a name="loio02e8f7d1016740b8adf68690f36df142__section_ycp_gqj_kbc"/>

## Key Benefits of the Service

-   With SAP Credential Store you can:

-   Create, store and manage cryptographic credentials, which your SAP BTP applications can use to access external services

-   Provide higher level of security by using multi-version cryptographic keys to encrypt or decrypt other cryptographic keys

-   Share service instances between spaces or subaccounts




## Features


<dl>
<dt><b>

Store credentials 

</b></dt>
<dd>

Use the repository to store passwords, cryptographic keys and keyrings for business applications running on Cloud Foundry and Kyma.



</dd><dt><b>

Retrieve credentials 

</b></dt>
<dd>

Retrieve passwords, cryptographic keys and keyrings to use them for authentication to external services.



</dd><dt><b>

Manage service instances 

</b></dt>
<dd>

Create, bind and share service instances by using SAP BTP cockpit or Cloud Foundry Command Line Interface \(cf CLI\).



</dd><dt><b>

Create service keys 

</b></dt>
<dd>

Create a service key if you need to use a service instance from an external application or an application deployed in another space.



</dd><dt><b>

Encrypt data with your own keys 

</b></dt>
<dd>

Your organization can control the encryption keys for data stored in SAP Credential Store by using the SAP Data Custodian service.



</dd>
</dl>



<a name="loio02e8f7d1016740b8adf68690f36df142__section_zmt_5wy_5sb"/>

## Environment

SAP Credential Store is available in the following environments:

-   Cloud Foundry environment
-   Kyma environment



<a name="loio02e8f7d1016740b8adf68690f36df142__section_pkk_smg_3nb"/>

## Overview Graphic

![](images/SAP_Credential_Store_Overview_6cd7b09.png)



## Tools

You can access the *Credential Store* tile in the SAP BTP cockpit, in your Cloud Foundry or Kyma space.



## Technical Constraints

You can use only **1** service instance per space.

SAP Credential Store offers service plans for different needs, from development and testing to production use. Each plan defines the number of bindings, namespaces, and credentials it supports, along with size limits for keys, passwords, total storage capacity, and request rate limits.

The following plans are available: **standard**, **free**, **trial** and **proxy**.

For more information on plan metrics and plan-specific restrictions, see [Service Plans and Metrics](service-plans-and-metrics-98cf2ed.md).



<a name="loio02e8f7d1016740b8adf68690f36df142__section_ewx_hc2_5gb"/>

## Regions

To check in which regions SAP Credential Store is available, see:

-   [Discovery Center: Credential Store](https://discovery-center.cloud.sap/#/serviceCatalog/credential-store?region=all&tab=service_plan)

-   [Cloud Foundry Regions and API Endpoints](https://help.sap.com/docs/btp/sap-business-technology-platform/regions-and-api-endpoints-available-for-cloud-foundry-environment?version=Cloud)



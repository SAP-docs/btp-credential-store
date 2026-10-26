<!-- loiodc5f087528c84bff92ab4a71940db9ff -->

# Create a Service Instance

Create a service instance for SAP Credential Store to enable your Cloud Foundry or Kyma application to consume it.



<a name="loiodc5f087528c84bff92ab4a71940db9ff__prereq_oxb_h1m_jsb"/>

## Prerequisites

-   You've enabled SAP Credential Store for your subaccount on your Cloud Foundry or Kyma space. See: [Initial Setup](../initial-setup-d5f1ce7.md) 

-   You've downloaded and installed the [Cloud Foundry command line interface](https://help.sap.com/products/BTP/65de2977205c403bbc107264b8eccf4b/4ef907afb1254e8286882a2bdef0edf4.html) \(cf CLI\).



## Context

> ### Restriction:  
> You can use only **1** service instance per space.

You can create a service instance in two ways:

-   By using [cf CLI](https://docs.cloudfoundry.org/devguide/services/managing-services.html#create). Execute:

    > ### Example:  
    > ```
    > cf create-service credstore standard mycredstore
    > ```

    > ### Note:  
    > When creating a proxy service instance by using the cf CLI, you must specify the `origin` parameter. For more information, see [Sharing Service Instances - Cloud Foundry CLI](sharing-service-instances-cloud-foundry-cli-1162b4b.md).

-   By using SAP BTP cockpit. To learn how, see the procedure below.




## Procedure

1.  Select the *Credential Store* tile and then choose *Create*.

    > ### Tip:  
    > Alternatively, you can go to your space, navigate to *Services* \> *Service Marketplace*, and from the upper right corner choose *Create* \> *Service Instance*.

2.  Select a service plan \(*trial*, *free*, *standard*, or *proxy*\).

    > ### Note:  
    > Use the *proxy* plan only if you want to share your service instance with other subaccounts or spaces. For more information, see: [Create a Proxy Service Instance](https://help.sap.com/docs/credential-store/sap-credential-store/sharing-service-instances-cockpit?version=Cloud#create-a-proxy-service-instance).

3.  Enter a name for your service instance.

4.  Depending on the selected plan, proceed as follows:

    -   For the *proxy* plan, choose *Next*, configure the required *Service GUID* parameter, and then choose *Create*. For more information, see [Create a Proxy Service Instance](https://help.sap.com/docs/credential-store/sap-credential-store/sharing-service-instances-cockpit?version=Cloud&ai=true#create-a-proxy-service-instance).

    -   For the *trial*, *free* and *standard* plan, choose *Create* to create the service instance directly, or choose *Next* to configure optional parameters before creating the service instance.

        Specify one or more parameters by uploading a JSON file or by entering the parameters manually in JSON format.

        ****


        <table>
        <tr>
        <th valign="top">

        Parameters
        
        </th>
        <th valign="top">

        Description
        
        </th>
        </tr>
        <tr>
        <td valign="top">
        
        `authentication.type` 
        
        </td>
        <td valign="top">
        
        Defines how applications authenticate to the SAP Credential Store service when accessing the Credential Store REST API.

        The default authentication method is `oauth:mtls`. For testing purposes, you can use `oauth:pwd` to enable OAuth authentication with username and password.

        For more information, see [Authentication](../rest-api/authentication-39175ca.md).
        
        </td>
        </tr>
        <tr>
        <td valign="top">
        
        `authentication.credentials-validity` 
        
        </td>
        <td valign="top">
        
        Defines the binding credential validity period in days.

        The default binding validity is 60 days for all authentication types.
        
        </td>
        </tr>
        <tr>
        <td valign="top">
        
        `encryption.payload` 
        
        </td>
        <td valign="top">
        
        Controls payload encryption.

        By default, it is enabled. To disable payload encryption, you can set the parameter to `disabled`.

        For more information, see [Encrypting Payloads](../rest-api/encrypting-payloads-7202e7a.md).
        
        </td>
        </tr>
        <tr>
        <td valign="top">
        
        `cmk-support.encryption-keys` 
        
        </td>
        <td valign="top">
        
        Defines the settings for customer-managed key \(CMK\) support.

        For more information, see [Enable Customer-Managed Keys \(CMK\)](../security/enable-customer-managed-keys-cmk-f15d2a7.md).
        
        </td>
        </tr>
        </table>
        
        For example:

        ```
        {
          "authentication": {
            "type": "oauth:pwd",
            "credentials-validity": 45
          },
          "encryption": {
            "payload": "disabled"
          },
          "cmk-support": {
            "encryption-keys": "customer"
          }
        }
        ```


5.  You can see your newly created instance in your space, by navigating to *Services* \> *Instances*.

6.  As a next step, you can bind your service instance to an application. See: [Bind a Service Instance](bind-a-service-instance-0aead0c.md)


**Related Information**  


[Creating Service Instances in Cloud Foundry](https://help.sap.com/docs/service-manager/sap-service-manager/creating-service-instances-in-cloud-foundry?version=Cloud)

[Using SAP BTP Services in the Kyma Environment](https://help.sap.com/docs/btp/sap-business-technology-platform/using-sap-btp-services-in-kyma-environment?version=Cloud)


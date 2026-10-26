<!-- loiob46d60687f894227af022f6cb6140d74 -->

# Customer-Managed Keys \(CMK\)

SAP Credential Store provides support for encryption with customer-managed keys \(CMK\) by integrating with the following SAP key management services:

-   [SAP Data Custodian: Key Management Service](https://help.sap.com/docs/sap-data-custodian/key-management-service/what-is-key-management-service-page?version=latest)

-   [SAP Key Management Service](https://help.sap.com/docs/SAP_Key_Management_Service/b553377444b348789f63437ed18cb789/fe3d07c535414dbf90bc69f324a5f35e.html)


SAP Credential Store can also be used in client-side encryption scenarios that require CMK support. In this case, a keyring used as key encryption key \(KEK\), is stored in SAP Credential Store. To learn more about KEKs and DEKs, see: [Local Encryption](../concepts/service-features-1d7da76.md#loio1d7da76133334bc6b2a0bcbb29bcb883__local_encryption)

When CMK is configured, then all credentials in a service instance will be encrypted with the same customer-managed key for the SAP BTP subaccount where the service instance is created. For more information about CMK, see:

-   [SAP Data Custodian: Key Management](https://help.sap.com/docs/sap-data-custodian/key-management-service/key-management?version=latest)

-   [Key Management](https://help.sap.com/docs/SAP_Key_Management_Service/b553377444b348789f63437ed18cb789/06ba706e7da64a8abcec59ee88cfab9f.html)


**Related Information**  


[Enable Customer-Managed Keys \(CMK\)](enable-customer-managed-keys-cmk-f15d2a7.md "")

[View CMK Encryption Details](view-cmk-encryption-details-76205b3.md "For each credential in SAP Credential Store, there is available information regarding its CMK encryption details.")


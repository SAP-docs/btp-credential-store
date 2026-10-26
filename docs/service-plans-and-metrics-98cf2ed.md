<!-- loio98cf2ed4de58442baf4f2ede9d70cb2b -->

# Service Plans and Metrics

SAP Credential Store offers service plans for different needs, from development and testing to production use.

Each plan defines the number of bindings, namespaces, and credentials it supports, along with size limits for keys, passwords, total storage capacity, and request rate limits. The following plans are available: **standard**, **free**, **trial** and **proxy**.

The table below compares the service plans and their key metrics.


<table>
<tr>
<th valign="top">

Plan

</th>
<th valign="top">

API Calls per Second

</th>
<th valign="top">

Bindings

</th>
<th valign="top">

Namespaces

</th>
<th valign="top">

Credentials

</th>
<th valign="top">

Key Size

</th>
<th valign="top">

Password Size

</th>
<th valign="top">

Total Size

</th>
</tr>
<tr>
<td valign="top">

standard

</td>
<td valign="top">

25

</td>
<td valign="top">

100

</td>
<td valign="top">

10,000

</td>
<td valign="top">

100,000

</td>
<td valign="top">

32 KB

</td>
<td valign="top">

4 KB

</td>
<td valign="top">

100 MB

</td>
</tr>
<tr>
<td valign="top">

free

</td>
<td valign="top">

3

</td>
<td valign="top">

3

</td>
<td valign="top">

10

</td>
<td valign="top">

10

</td>
<td valign="top">

32 KB

</td>
<td valign="top">

4 KB

</td>
<td valign="top">

0.1 MB

</td>
</tr>
<tr>
<td valign="top">

trial

</td>
<td valign="top">

3

</td>
<td valign="top">

3

</td>
<td valign="top">

10

</td>
<td valign="top">

10

</td>
<td valign="top">

32 KB

</td>
<td valign="top">

4 KB

</td>
<td valign="top">

0.1 MB

</td>
</tr>
<tr>
<td valign="top">

proxy

</td>
<td valign="top">

25

</td>
<td valign="top">

100

</td>
<td valign="top">

10,000

</td>
<td valign="top">

100,000

</td>
<td valign="top">

32 KB

</td>
<td valign="top">

4 KB

</td>
<td valign="top">

100 MB

</td>
</tr>
</table>





### standard

The standard plan is available to customers with Cloud Platform Enterprise Agreement \(CPEA\) accounts, which use a consumption-based pricing model for SAP BTP services. It is limited to one service instance per space.

The plan supports passwords, keys, and keyrings. By default, authentication is set to `BASIC` with payload encryption enabled. OAuth key `(oauth:key`\) authentication is also supported. When used, payload encryption can be disabled. Only credential status updates are supported through PATCH operations.



### free

The free plan is available in productive accounts. It is limited to one instance per space.

This plan supports passwords, keys, and keyrings. It shares the same authentication and payload encryption settings as `standard`. For more information, see [Using Free Service Plans](https://help.sap.com/docs/btp/sap-business-technology-platform/using-free-service-plans?version=Cloud).



### trial

The trial plan is available in trial accounts. It supports passwords, keys, and keyrings, and shares the same authentication and payload encryption settings as `free`. For more information, see [Trial Account or Free Tier Offering: When to Use Which?](https://help.sap.com/docs/btp/sap-business-technology-platform/trial-accounts-and-free-tier?version=Cloud#trial-account-or-free-tier-offering:-when-to-use-which?).



### proxy

A proxy plan inherits the standard plan along with its metrics. It is only applied to scenarios that require service instance sharing. For more information, see: [Share, Unshare, and Authorize a Service Instance](https://help.sap.com/docs/credential-store/sap-credential-store-a73ea65b921c4cbbb3bb94aef9c0eea4/share-unshare-and-authorize-service-instance?locale=en-US&state=DRAFT&version=Internal).

> ### Restriction:  
> If you create multiple proxy instances related to a single standard instance, then all these proxy instances together will be allowed to create up to 100,000 credentials. The same rule applies to all other metrics – they can altogether make up to 25 calls per second, or bind up to 100 applications, and so on.



## Changing Service Plans

You can change the plan of an existing service instance using the Cloud Foundry CLI:

```
cf update-service my-credstore -p standard
```

This command updates the service instance to the standard plan.



### Supported Plan Changes


<table>
<tr>
<th valign="top">

From

</th>
<th valign="top">

To

</th>
<th valign="top">

Supported

</th>
<th valign="top">

Notes

</th>
</tr>
<tr>
<td valign="top">

trial

</td>
<td valign="top">

free, standard

</td>
<td valign="top">

Yes

</td>
<td valign="top">

Standard requires a CPEA account.

</td>
</tr>
<tr>
<td valign="top">

free

</td>
<td valign="top">

standard

</td>
<td valign="top">

Yes

</td>
<td valign="top">

Standard requires a CPEA account. Extra-large requires prior approval.

</td>
</tr>
<tr>
<td valign="top">

free

</td>
<td valign="top">

trial

</td>
<td valign="top">

No

</td>
<td valign="top">

—

</td>
</tr>
<tr>
<td valign="top">

standard

</td>
<td valign="top">

trial, free

</td>
<td valign="top">

No

</td>
<td valign="top">

—

</td>
</tr>
</table>


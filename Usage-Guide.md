## Installation

Copy all files from the install/ subdirectory to your WHMCS directory, while keeping the folder structure intact. 

E.g.

`install/modules/registrars/ispapi/ispapi.php`
`=> $YOUR_WHMCS_ROOT/modules/registrars/ispapi/ispapi.php`

## Update

To update the module, the right way is to simply upload the new version via FTP.

## Configuration

### Reseller Credentials

Within the WHMCS Admin area, go to

`Setup > Products/Services > Domain Registrars`

Activate the new registrar ”**ISPAPI vx.y.z**”, and enter your HEXONET credentials. You can create your account here: https://www.hexonet.net/sign-up

If you want to use the “TestMode”, you have to create your OTE account here: https://www.hexonet.net/signup-ote 

![configuration](https://user-images.githubusercontent.com/229425/88296702-526fb200-ccff-11ea-936b-efde3bd1eaa6.png)

> **Make sure that the account you are using is set to renewal mode 'Expire Domain' (AUTOEXPIRE) in your Control Panel, otherwise, domains might be renewed without being paid for by the customer**

To set renewal mode, navigate on Control Panel: click on your user name at top right ` > Products > Domain Name Settings > Renewal Mode for New Domains > select 'Expire Domain' > click on 'Save'`

Note: The renewal mode setting is only applied on the new domain registrations in your account.

### Using restrictive role user

It is also possible to use a restrictive role user. Here the list of commands ordered by whmcs module, that you need to whitelist to be able to use the modules.

In our [control panel](https://account.hexonet.net) click on your username and then navigate to `Settings > Share Access`. Create/edit your role user and add the below commands to the textarea of the `Access Control` section.
Please follow the syntax explained e.g.

```
QueryDomainList():DENY
QueryExtendedDomainList():DENY
DeleteDomain():DENY
RenewDomain(domain = *.uk, period = 1):DENY
RenewDomain():ALLOW
```

*whmcs-ispapi-premiumdns*
* StatusUser
* CreatePremiumDNS
* StatusDNSZone
* UpgradePremiumDNS
* PayPremiumDNSRenewal
* UpdateDNSZone
* QueryDomainRepositoryInfo
* StatusDomain
* StatusPremiumDNS
* QueryDNSZoneStats
* ModifyDomain

*whmcs-ispapi-pricingimporter*

(deprecated as of `Registrar TLD Sync feature available since WHMCS 7.10)
* CheckAuthentication
* QueryUserClassList
* StatusUser
* StatusUserClass

*whmcs-ispapi-registrar*
* StatusDomainApplication
* CheckDomains
* QueryDomainSuggestionList
* StatusUser
* CheckAuthentication
* SetEnvironment
* StatusDomain
* ModifyDomain
* TradeDomain
* StatusContact //may change with X-CA-DISCLOSURE removal
* ModifyContact //may change with X-CA-DISCLOSURE removal
* QueryDomainList
* DENIC_CreateAuthInfo1
* RequestDomainAuthInfo
* ConvertIDN
* QueryDNSZoneRRList
* UpdateDNSZone
* AddNameserver
* ModifyNameserver
* DeleteNameserver
* AddDomain
* AddDomainApplication
* TransferDomain
* RenewDomain
* PushDomain
* StatusDomainTransfer
* StatusObjectLog
* QueryObjectLogList
* CheckDomainTransfer
* QueryDomainOptions
* PayDomainRenewal
* DeleteDomain
* StatusAccount
* StatusDomainTrade
* QueryDomainPendingRegistrantVerificationList
* ResendDomainTransferConfirmationEmails
* **NEW v1.12.3** QueryEventList (**deprecated** since 4.0.0)
* **NEW v3.1.0** QueryDNSZoneRRList, StatusDNSZone, UpdateDNSZone, GetEnvironment

*whmcs-ispapi-domainimport*
* QueryDomainList

*whmcs-ispapi-helper* (used by domainimport and premium dns module)
* StatusDomain
* StatusContact
* CheckAuthentication

*whmcs-ispapi-backorder*
* CheckAuthentication
* AddDomainApplication 

*whmcs-ispapi-domainchecker*
* CheckDomains
* QueryDomainSuggestionList
* ConvertIDN
* CheckAuthentication
* QueryDomainWhoisInfo

*whmcs-ispapi-ssl*
* StatusUser
* CheckAuthentication
* CreateSSLCert
* QueryOrderList
* ParseSSLCertCSR
* QuerySSLCertDCVEmailAddressList
* ExecuteOrder
* StatusSSLCert
* ResendSSLCertEmail
* CheckAuthentication

*whmcs-ispapi-widget-account*
* StatusAccount
* QueryUserObjectStatistics

### Domain Contact Verification / IRTP

Inter-Registrar Transfer Policy (IRTP). It governs the domain name transfers between ICANN registrars. The IRTP includes changes to domain ownership. Small changes to a domain name’s registrar first name, last name, organization, and email address trigger the validation process.

Have a read more about IRTP [here](https://wiki.hexonet.net/wiki/IRTP)

IRTP handling is supported in WHMCS since version 7.6. We have adapted our ISPAPI registrar module to support the feature.

We have introduced two options in the registrar module configuration settings. (`<WHMCS admin area> Setup > Products/Services > Domain Registrars > ISPAPI > Configure`)

     Options One: Check to use IRTP feature from our API.
     Options Two: Check to act as Designated Agent for all contact changes. Ensure you understand your role and responsibilities before checking this option.

#### Option One:

In order to handle the IRTP process from our API, you have to obtain verifiable DA (Designated Agent) status to act on behalf of the new registrant of a domain name.

* "navigate on the control panel: `Reseller Controls > Product Settings > Domain Settings`. Under the "gTLD Inter-Registrar Transfer Policy" section first read the terms, implement the legal changes, and finally verify your Designated Agent status and your wish to alter the ModifyDomain command for IRTP compliance.

* Whenever your customer evokes a material change of registrant, the Reseller must submit the change as the DA for the new registrant.

* The prior (old) registrant will always be sent an authorization email, and they will have fourteen (14) days to confirm the change.

* The opt-out of the sixty (60) transfer lock is enabled for module Resellers by default. However, if a Reseller wishes to opt-IN (disable the automatic opt-out) to the registrar transfer lock so that they can immediately process Change of Registrant requests with added security (for Change of Registrant when email addresses are not working), resellers can simply enable the checkbox stating "Disable the automatic opt-out. Registrant changes are processed in realtime, but domains will also get transfer-locked for 60 days. Dependant on fallback being enabled."


#### Option Two (suggested!):

By checking this option you will be automatically acting as Designated Agent(DA) for the new and old registrant.
Our registrar module confirms the DA status by sending the following X-flags in the TraadeDomain command:

            "X-CONFIRM-DA-OLD-REGISTRANT" => 1,
            "X-CONFIRM-DA-NEW-REGISTRANT" => 1

Read more [here](https://docs.whmcs.com/Domain_Contact_Verification) about IRTP handling via WHMCS.

Note: If you wish to handle IRTP via WHMCS, make sure you have removed your changes(if applied) in the control panel under the "gTLD Inter-Registrar Transfer Policy"

### Web Apps Support

This feature can be enabled in the Registrar Module configuration. When enabled, your customers can connect Web Apps to their domains in case the related DNSZone is managed by HEXONET (Active Addon `DNS Management`).
For now, we only have integrated `G Suite`, just let us know if further Web Apps are of high demand for you. Here the ones HEXONET in general supports on API-side: [Web Apps](https://www.hexonet.net/products/webapps).

Here some impressions:
![Web App Overview](https://user-images.githubusercontent.com/229425/88299287-7b457680-cd02-11ea-912f-61623d72c265.png)
![Web App Connecting](https://user-images.githubusercontent.com/229425/88299417-9dd78f80-cd02-11ea-8fd5-91770c61887b.png)
![Web App Disconnecting](https://user-images.githubusercontent.com/229425/88299483-b34cb980-cd02-11ea-87a2-290248002272.png)


## Nameservers

If you want to use DNS, URL or Email forwarding, domains must resolve to the ISPAPI nameserver cluster (**ns1.ispapi.net, ns2.ispapi.net, ns3.ispapi.net**).

You might want to enter them in `Setup > General Settings > Domains` as **Default Nameservers** for your customers:

![nameservers](https://www.hexonet.net/files/whmcs/registrar/nameservers.png)

You can also create your own nameserver hostnames and use them, as long as they are registered and resolve to the correct IP addresses. 

## Firewall configuration

We connect to `http://api.ispapi.net/api/call.cgi` or `https://api.ispapi.net/api/call.cgi`, depending on your registrar module configurartion. This means ports 80 and 443 have to be open.

## Cronjob configuration

Note: When installing WHMCS 7.6 and above, it is already enabled by default.

In order to have your WHMCS always synchronized with our systems, you should make sure to run the WHMCS Domain Sync at least once per day: 

`php -q $YOUR_WHMCS_ROOT/crons/domainsync.php`

More information about the Domain Sync can be found here:

http://docs.whmcs.com/Domains_Tab#Domain_Sync_Enabled

## Widgets

We have several widgets that are available [here](https://github.com/hexonet?utf8=%E2%9C%93&q=whmcs-ispapi-widget-&type=&language=).

## Additional domain fields

The registration of some domain extensions requires sometimes additional domain fields (e.g. Legal Type and CIRA Agreement for .CA domain).

In order to provide this additional fields on the registration page and map them with our module, you have to  inject our HEXONET specific configuration in the **$additionaldomainfields** array.

> Prior to WHMCS 7.0, this file was located at /includes/additionaldomainfields.php

> From WHMCS 7.0 on, to add new additional domains fields, create a new file named additionalfields.php within the /resources/domains/ directory.

### HEXONET's additional domain fields ###

If you want to customize an additional domain field configuration, just copy the code of the appropriate domain extension out of file `/modules/registrars/ispapi/additionaldomainfields_sample.php` and add it *AFTER* the above mentioned code and apply your customizing.

### Auto-prefill fields

For some of the additional domain fields, it makes sense to prefill them with data out of client details:

* VAT ID input fields
* DK Hostmaster User ID input fields
* .CA: Contact Language (X-CA-LANGUAGE)

Let us know if you need other fields also being prefilled.

#### DK Hostmaster User ID

Create a new custom field through `Setup > Client Custom Fields` using the below configuration:

**Field Name**: DK-Hostmaster User ID

**Field Type**: Text Box

No further configuration settings necessary.

In case your clients provide their data, it will be pre-filled accordingly.

### Special configuration properties ###

Our module supports the following configuration properties (just for your understanding):

 * **Ispapi-Name** (string): Name of the parameter in our backend system API 

 * **Ispapi-Options** (string): Comma-separated list of parameter values, the order must match the ones provided in property **Options**. The mapping of values from **Options** to **Ispapi-Options** is stored in **Ispapi-Replacements**

 * **Ispapi-Replacements** (array): If the parameter value is a valid key of this array, it gets replaced by the respective value. Indirect use via Ispapi-Options is preferred, direct use makes sense to map older values for backward compatibility.

## Pricing Import

For WHMCS < 7.10: Check our [Pricing Importer AddOn](https://github.com/hexonet/whmcs-ispapi-pricingimporter).

For WHMCS >= 7.10: Use the `Registrar TLD Sync` feature which you can find in the menu Utilities.

## HEXONET as Lookup Provider

The HEXONET lookup provider yields high-performance availability checks of the domains using our fast API. For the domains that are not supported by HEXONET, the lookup fallbacks to WHOIS. In order to utilize this feature, you just have to choose “HEXONET” (The one with the logo HEXONET ISPAPI) in the lookup provider suggestions.

![hexoet_as_lookup](https://user-images.githubusercontent.com/229425/89773678-ae5e7700-db04-11ea-9a70-947983c40ab5.png)

> This new lookup feature requires at least WHMCS version 7.3

Configure the lookup provider by activating the suggestion engine for accurate and efficient search results. 
You can customize our sugestion engine's default settings by using the additional configuration options provided.
The TLD List selection field is provided by WHMCS itself and can't be influenced/skipped by our integration. Use `CTRL+A` to select all TLDs for lookup over HEXONET.

![lookup](https://user-images.githubusercontent.com/229425/89773713-c1714700-db04-11ea-860c-fa947cc6e5ca.png)

The Suggestion Engine provides fast domain suggestions based on the searched domain or keyword.

HEXONET is now providing Aftermarket and Registry premium domains support. (Without having to install our ISPAPI High-Performance DomainChecker Module)

In order to see premium domains suggestions in the search results, configure the “Premium Domains” section in WHMCS.

![premium_domains](https://www.hexonet.net/files/whmcs/registrar/premiu_domains.png)

In order to configure your price markups for premium domains, you can use the “Configure” button.

![premium_conf](https://www.hexonet.net/files/whmcs/registrar/premium_domains_configuration.png)

**NOTE:** Since WHMCS 7.10, you can define a list of TLDs that have to be checked over the Lookup Provider.
We suggest to select _ALL_ TLDs you want to offer, even if you are not offering them over HEXONET / ISPAPI.

# Search example

![search_example](https://www.hexonet.net/files/whmcs/registrar/search_example.png)

## UTF-8 Support

For **WHMCS < 5**, if the system charset for WHMCS is set to utf8, the ISPAPI module will enable some workarounds to support UTF-8 for domain registrations, transfers, and contact updates.

For **WHMCS >= 5**, it uses the original unmodified parameters as provided by the system.

**WHMCS >= 6** decided to strip the umlauts in domain names and contacts. This module is able to fix this issue and will keep the umlauts.

In any case, the module should be able to handle umlauts and special characters in whois contacts, as long as the respective registry supports it.

For registries that don't support umlauts, some characters will be mapped automatically, e.g. é to e, ö to oe and so on.

## IDN Support

In order to support IDN domains, it is required to activate the ‘Allow IDN Domains’ option in the WHMCS Admin area under:

`Setup > General Settings > Domains > Allow IDN Domains`

## Domain Name WHOIS Privacy

The registrar module fully supports the WHOIS Privacy service WHOISTRUSTEE.com:

![whoistrustee](https://www.hexonet.net/files/whmcs/registrar/whois_trustee.gif)

Support for WHOIS Privacy (aka ID Protection in WHMCS) been integrated into two ways:

**Support for the new WHMCS 'toggle ID protection' functionality**

Whenever the ID protection flag gets enabled or disabled in the WHMCS Admin area, the module synchronizes the new protection status to the domain.

This functionality is compatible with the WHMCS API “domaintoggleidprotect” call.

> If the ID Protection flag gets disabled in the Admin area, clients will not be able to re-enable WHOIS Privacy themselves, but it can only be re-enabled by an admin!

### Client area WHOIS Privacy management

The registrar module registers a new client area function, which will only be visible when using a template that's compatible with the new WHMCS 5 default one.

In the `Management Tools` section of a domain that got ID Protection enabled, there's a new item called `WHOIS Privacy`.

![whois_privacy_management](https://www.hexonet.net/files/whmcs/registrar/whois_privacy_management.png)

Using that new function, a client can verify the current protection status, and enable or disable it automatically.

The new WHOIS Privacy page looks as follows (protection is enabled in the example):

![whois_privacy_page](https://www.hexonet.net/files/whmcs/registrar/whois_privacy_page.png)


## Special features

### .CA Registrant WHOIS Privacy

The new WHOIS Privacy page for .CA domain names looks as follows (protection is enabled in the example):

![ca_whois_privacy](https://www.hexonet.net/files/whmcs/registrar/ca_registrant_whois_privacy.png)

### .CA Change of Registrant


The Change of Registrant page for .CA domain names are available under the Management Tools of a .CA domain.


### .IT .CH .SE .SG .LI Change of Registrant

The change of Registrant of these TLDs requires a special procedure called TRADE. This function is available under the Management Tools of the domain.

### .SWISS Registrations

Our registrar module is now supporting .SWISS registrations. (This function requires WHMCS 6.x)

.SWISS domain names are different and cannot be registered with the normal **AddDomain** command. 

In order to apply for a .SWISS domain name it is always required to request a domain application with the **AddDomainApplication** command and to provide the class 'GOLIVE'.

Moreover .SWISS registrations require 2 additional domain fields. Please add the following code at the end of the **/resources/domains/additionalfields.php** file:

	## .SWISS DOMAIN REQUIREMENTS ##
	$additionaldomainfields[".swiss"] = array();
	$additionaldomainfields[".swiss"][] = array(
		        "Name" => "Enterprise ID",
		        "Type" => "text",
		        "Required" => true,
			    "Description" => "(must be CHE followed by 9 digits)",
		        "Ispapi-Name" => "X-SWISS-REGISTRANT-ENTERPRISE-ID",
	);
	$additionaldomainfields[".swiss"][] = array(
		        "Name" => "Intended use",
		        "Type" => "text",
		        "Required" => true,
		        "Ispapi-Name" => "X-CORE-INTENDED-USE",
	);

This function uses HOOKS and in order to activate these hooks you have to go to:

`Setup > Products/Services > Domain registrars`, click the “Configure” button in the ISPAPI module line and finally click “Save Changes”.

**Example of a .SWISS registration:**

 *  Customer register a .SWISS domain (like he will register a normal domain)
 *  Once the invoice paid, the domain application will be sent
 *  The domain will be set to **PENDING** until the application process has been completed
 *  A cronjob is checking the application status once a day
       - If the application is **successful** the domain will be set to **ACTIVE** and the customer will be able to manage it.
       - If the application is **failed**, the domain will be set to **CANCELLED** and you will have to **refund the customer manually**.

In order to work automatically the WHMCS Cron job has to be configured properly. Please have a look at this page: http://docs.whmcs.com/Crons

Further information regarding .SWISS is available in our wiki: https://wiki.hexonet.net/wiki/SWISS 

### SRV Records support

WHMCS doesn't allow SRV records. Our module makes it possible!

In order to activate that you have to update the clientareadomaindns.tpl file in your template directory.

In this file you will find 2 `<select>` tags. In the first you will have to add the following code:

` <option value="SRV"{if $dnsrecord.type eq "SRV"} selected="selected"{/if} >SRV</option>`

In the second you should add:

` <option value="SRV">SRV</option>`

Between the 2 tags, there is an if statement, here you have to replace 

`{if $dnsrecord.type eq "MX"}`

with 

`{if $dnsrecord.type eq "MX" || $dnsrecord.type eq "SRV"}`

Now you are ready to support SRV records! 

### DNSSEC Management support

>** Please be advised that HEXONET’s nameserver cluster doesn't support DNSSEC yet, so you will need to set up your own DNSSEC enabled nameservers for now.**

In order to activate this feature, within the WHMCS Admin area, go to

`Setup > Products/Services > Domain Registrars > ISPAPI`

and activate the **DNSSEC** checkbox.

In the domain details, a new “DNSSEC Management” section will be displayed.
This feature allows your customers to add DS and KEY records and set the maxSigLife.

![dnssec](https://www.hexonet.net/files/whmcs/registrar/dnssec_management_support.png)


## Ispapi Domain Import Addon

This module is no longer included in our registrar module.
We have separated it as a standalone add-on module which is available [here](https://github.com/hexonet/whmcs-ispapi-domainimport/).

## Support

If you cannot find what you need here, please visit our online wiki or contact our support and we will be happy to assist you.
- **Wiki:** wiki.hexonet.net
- **Technical Support:** https://hexonet.support or help@hexonet.support





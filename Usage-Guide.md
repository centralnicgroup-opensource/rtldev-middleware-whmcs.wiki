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

Activate the new registrar ”**ISPAPI v1.x.x**”, and enter your HEXONET credentials. You can create your account here: https://www.hexonet.net/sign-up

If you want to use the “TestMode”, you have to create your OTE account here: https://www.hexonet.net/signup-ote 

![configuration](https://www.hexonet.net/files/whmcs/registrar/configuration.png)

> **Make sure that the account you are using is set to renewal mode 'Expire Domain' (AUTOEXPIRE) in your Control Panel, otherwise, domains might be renewed without being paid for by the customer**

To set renewal mode, navigate on Control Panel: click on your user name at top right ` > Products > Domain Name Settings > Renewal Mode for New Domains > select 'Expire Domain' > click on 'Save'`

Note: The renewal mode setting is only applied on the new domain registrations in your account.

### Using restrictive role user

It is also possible to use a restrictive role user. Here the list of commands ordered by whmcs module, that you need to whitelist to be able to use the modules.

*whmcs-ispapi-pricingimporter*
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

### Domain Contact Verification / IRTP

Inter-Registrar Transfer Policy (IRTP). It governs the domain name transfers between ICANN registrars. The IRTP includes changes to domain ownership. Small changes to a domain name’s registrar first name, last name, organization, and email address trigger the validation process.

Have a read more about IRTP [here](https://wiki.hexonet.net/wiki/IRTP)

IRTP handling is supported in WHMCS since version 7.6. We have adapted our ISPAPI registrar module to support the feature.

We have introduced two options in the registrar module configuration settings. (`<WHMCS admin area> Setup > Products/Services > Domain Registrars > ISPAPI > Configure`)

     Options One: Check to use IRTP feature from our API.
     Options Two: Check to act as Designated Agent for all contact changes. Ensure you understand your role and responsibilities before checking this option.

## Option One:

In order to handle the IRTP process from our API, you have to obtain verifiable DA (Designated Agent) status to act on behalf of the new registrant of a domain name.

* "navigate on the control panel: `Reseller Controls > Product Settings > Domain Settings`. Under the "gTLD Inter-Registrar Transfer Policy" section first read the terms, implement the legal changes, and finally verify your Designated Agent status and your wish to alter the ModifyDomain command for IRTP compliance.

* Whenever your customer evokes a material change of registrant, the Reseller must submit the change as the DA for the new registrant.

* The prior (old) registrant will always be sent an authorization email, and they will have fourteen (14) days to confirm the change.

* The opt-out of the sixty (60) transfer lock is enabled for module Resellers by default. However, if a Reseller wishes to opt-IN (disable the automatic opt-out) to the registrar transfer lock so that they can immediately process Change of Registrant requests with added security (for Change of Registrant when email addresses are not working), resellers can simply enable the checkbox stating "Disable the automatic opt-out. Registrant changes are processed in realtime, but domains will also get transfer-locked for 60 days. Dependant on fallback being enabled."


## Option Two:

By checking this option you will be automatically acting as Designated Agent(DA) for the new and old registrant.
Our registrar module confirms the DA status by sending the following X-flags in the TraadeDomain command:

            "X-CONFIRM-DA-OLD-REGISTRANT" => 1,
            "X-CONFIRM-DA-NEW-REGISTRANT" => 1

Read more [here](https://docs.whmcs.com/Domain_Contact_Verification) about IRTP handling via WHMCS.

Note: If you wish to handle IRTP via WHMCS, make sure you have removed your changes(if applied) in the control panel under the "gTLD Inter-Registrar Transfer Policy"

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

The registration of some extensions requires sometimes additional domain fields. (e.g. Legal Type and CIRA Agreement for .CA domain)

In order to provide this additional fields on the registration page and map them with our module, you have to extend the **$additionaldomainfields** array.

> Prior to WHMCS 7.0, this file was located at /includes/additionaldomainfields.php

> From WHMCS 7.0 on, to add new additional domains fields, create a new file named additionalfields.php within the /resources/domains/ directory.

Our module supports the following config fields: **Ispapi-Name**, **Ispapi-Options**, **Ispapi-Replacements**, **Ispapi-IgnoreForCountries**, and **Ispapi-Eval**.

 * **Ispapi-Name** (string): Name of the parameter in Ispapi 

 * **Ispapi-Options** (string): Comma-separated list of parameter values, the order must match the ones in **Options**. The mapping of values from **Options** to **Ispapi-Options** is stored in **Ispapi-Replacements**

 * **Ispapi-Replacements** (array): If the parameter value is a valid key of this array, it gets replaced by the respective value. Indirect use via Ispapi-Options is preferred, direct use makes sense to map older values for backward compatibility.

 * **Ispapi-Eval** (string): PHP code to execute, the parameter value after all replacements is stored in $value 

In our module, you will find a file named “additionaldomainfields_sample.php” containing a lot of preconfigured extensions running with our systems. (updated on a regular basis) This file will assist you configuring the WHMCS additional domain fields.

Examples:

	// Maps the "Application Purpose" value on the Ispapi parameter
	// "X-US-NEXUS-APPPURPOSE". 
	// e.g. for "Government purposes": X-US-NEXUS-APPPURPOSE=P5 
	$additionaldomainfields[".us"][] = array( 
                	"Name" => "Application Purpose", 
                	"Type" => "dropdown", 
                	"Ispapi-Name" => "X-US-NEXUS-APPPURPOSE", 
                	"Ispapi-Options" => ",P1,P2,P3,P4,P5", 
                	"Options" => ",P1 - Business use for profit,P2 - Non-profit business; club; association; religious organization; etc.,P3 - Personal Use,P4 - Educational purposes,P5 - Government purposes", 
                	"Default" => "", 
                	"Required" => true

	// Maps the "Nexus Country" value on the Ispapi parameter
	// "X-US-NEXUS-VALIDATOR", converting to uppercase. 
	// e.g. for "de": X-US-NEXUS-VALIDATOR=DE 
	$additionaldomainfields[".us"][] = array( 
        	"Name" => "Nexus Country", 
        	"Type" => "text", 
        	"Description" => "<div>Specify the two-letter country-code of the registrant (if Nexus Category is either C31 or C32).</div>", 
        	"Size" => "2", 
        	"Default" => "", 
        	"Required" => false, 
        	"Ispapi-Name" => "X-US-NEXUS-VALIDATOR", 
        	"Ispapi-Eval" => '$value = strtoupper($value);' 
	);

For .it:

	// Custom local presence service for .it 
	$my_local_presence = array( 
		"FIRSTNAME" => "John", 
		"LASTNAME" => "Doe", 
		"ORGANIZATION" => "Local Presence", 
		"STREET" => "Via Presence 123", 
		"CITY" => "Milano", 
		"STATE" => "MI", 
		"ZIP" => "12345", 
		"COUNTRY" => "IT", 
		"PHONE" => "+39.123456", 
		"EMAIL" => 'info@localprecense.it' 
	); 

	$additionaldomainfields[".it"][] = array( 
		"Name" => "Local Presence", 
		"Type" => "dropdown", 
		"Options" => ",Use Local Presence Service", 
		"Default" => "", 
		"Required" => false, 
		"Ispapi-Options" => "0,1", 
		"Ispapi-Eval" => 'if ( $value ) { 
		        $command["OWNERCONTACT0"] = $my_local_presence; 
		        $command["ADMINCONTACT0"] = $my_local_presence; 
		}' 
	);

## HEXONET as Lookup Provider

The HEXONET lookup provider yields high-performance availability checks of the domains using our fast API. For the domains that are not supported by HEXONET, the lookup fallbacks to WHOIS. In order to utilize this feature, you just have to choose “HEXONET” (The one with the logo HEXONET ISPAPI) in the lookup provider suggestions.

( `Setup > Products/Services > Domain Pricing` )

![hexoet_as_lookup](https://www.hexonet.net/files/whmcs/registrar/hexonet_as_lookup_provider.png)

> This new lookup feature requires at least WHMCS version 7.3

Configure the lookup provider by activating the suggestion engine for accurate and efficient search results. 

![lookup](https://www.hexonet.net/files/whmcs/registrar/configure_lookup_provider.png)

The Suggestion Engine provides fast domain suggestions based on the searched domain or keyword.

HEXONET is now providing Aftermarket and Registry premium domains support. (Without having to install our ISPAPI High-Performance DomainChecker Module)

In order to see premium domains suggestions in the search results, configure the “Premium Domains” section in WHMCS.

![premium_domains](https://www.hexonet.net/files/whmcs/registrar/premiu_domains.png)

In order to configure your price markups for premium domains, you can use the “Configure” button.

![premium_conf](https://www.hexonet.net/files/whmcs/registrar/premium_domains_configuration.png)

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





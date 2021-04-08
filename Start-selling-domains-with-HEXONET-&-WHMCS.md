# Introduction
Firstly, we want to welcome you on board. We are always interested in making our WHMCS integration and documentation better. So, in case you want to provide us some feedback, you're welcome.
We have a very short release cycle and can release patches and new features quickly, if necessary.

Back to topic, here the steps described in short about how to start with us using WHMCS.

## HEXONET

Since 1999, HEXONET has been a leading developer and service provider of reseller technologies for the domain industry, including domain backordering. Thousands of resellers, startups and service providers from around the world trust HEXONET as their domain platform provider. Today, HEXONET manages about four million domains for its clients.

## WHMCS

WHMCS is an all-in-one domain provisioning, client management, billing/invoicing, and client support solution for any business selling through a website. By coupling WHMCS with HEXONET's registrar module, anyone can start reselling hundreds of profitable domain name extensions (TLDs) quickly and in ease.

If you have not yet WHMCS set up, please follow their [Installation Guide](https://docs.whmcs.com/Installing_WHMCS) which explains this completely and well.
System Requirements can be found [here](https://docs.whmcs.com/System_Requirements) - there you'll also find notes about the support of specific platforms like Windows. You should be aware of all that.

# Migrating

## Migrating from any other registrar to HEXONET

If you have doubts related to prices, please contact our [Sales Department](https://www.hexonet.net/contact).
We are highly interested in helping you getting your domain portfolio migrated to us - just get in touch with us [here](https://hexonet.support/). We are experienced with migrations and have tools ready for this.

**The customer is king**, is a principle to which we ascribe.

## Importing existing Domains

If you started with any other frontend, hosting solution or custom solution and you're already having domains on your account at HEXONET, you can still start with WHMCS. We offer a domain importer addon for free. First please follow the below guide to set up WHMCS and our ISPAPI Registrar Module correctly and then dive into our domain importer addon. Find direct links to that module and its documentation [here](https://www.hexonet.net/en/resellers/integration#whmcs).
NOTE: if you import domain with activated trustee service, be aware of that these costs won't be invoiced in WHMCS as WHMCS itself has no built-in support for a trustee service domain addon. Feel free to upvote our feature request for this [here](https://requests.whmcs.com/topic/integrate-trustee-service-as-generic-domain-add-on).

FYI: In very old releases we bundled the domain importer add-on with our registrar module, this is no longer the case.

## Migrating from HEXONET's Registrar Module to the ISPAPI one

Some of our customers started with the HEXONET module as it is shipped with WHMCS. The ISPAPI Registrar Module is the maintained white-label version of the HEXONET Module. Migrating can be done by following the chapters below of this guide and then going through these steps:

* Reconfigure Domain Pricing from `Hexonet` to `Ispapi`. Navigate to `Setup > Products/Services > Domain Pricing` - see column `Auto-Registration`.
* Reconfigure `Registrar` to `Ispapi` of all domain names related to Registrar `Hexonet`. Visit Domain Details in Admin Area therefore. The probably easiest way, is doing that over the database directly. I am not aware of a bulk feature for this in WHMCS up to now.
* Ensure to have file `hexonet_summary.php` deleted (an old and deprecated HEXONET widget) - just in case you're using it. WHMCS Widget folder can be found under path `/modules/widgets` of your WHMCS instance. A replacement for that widget can be found in our github namespace [here](https://github.com/hexonet/whmcs-ispapi-widget-modules).
* You can now deactivate the HEXONET module as the ISPAPI module is used as replacement.
* Ensure to check the Additional Domain Fields setup for TLDs offered over us. Read more about that [here](https://github.com/hexonet/whmcs-ispapi-registrar/wiki/Start-selling-domains-with-HEXONET-&-WHMCS#additional-domain-fields)

NOTE: Since v4.4.0 of the ISPAPI Registrar Module we offer a button to get this covered with a single click.
![migrationbttn](https://user-images.githubusercontent.com/229425/93334502-56164580-f825-11ea-846e-e5f09e2be08f.png)

# Create a HEXONET Account

We have two systems:
* an Operational Test & Evaluation (OT&E) system and
* a LIVE system ("the real world")

The OT&E system is thought for integration tests and everything you're doing there is for free - but ordered products are then also not existing in real. With an OT&E account, all functionality and transactional processes can be tested thoroughly.The LIVE system corresponds to the real world system and comes with costs for ordered products and services.

LIVE System Signup can be done [here](https://www.hexonet.net/cart?signup=true).
OT&E System Signup can be done [here](https://www.hexonet.net/signup-ote).

Your account will then be used in WHMCS for ordering our products and services and for managing them.
The creation of your account is completely free of charge.

Once your account is created, a confirmation email with connection information will be provided to you via email.

# Making Settings at HEXONET

## Setting the default renewal mode for domains

Please visit our own Frontend that we offer our customers for free here: [LIVE System](https://account.hexonet.net) or [OT&E System](https://account-ote.hexonet.net/).

Click on your user name at top right and navigate to `Products > Domain Name Settings > Renewal Mode for New Domains`. Here select 'Expire Domain' and press 'Save'.

Note: The renewal mode setting is only applied to new domain registrations in your account. If you already have domains registered in your account, but not available in WHMCS - use our domain importer addon, but ensure to reconfigure also the renewal mode of all such domains to `expire` too.

This is necessary to avoid domains are getting automatically renewed and causing costs for you and in WHMCS they are not or even won't get renewed by the customer.

# Making Settings in WHMCS

## Registrar Module Installation / Upgrade

A Registrar Module connects WHMCS to the Domain Registrar's System.

### Upgrading

**IMPORTANT** Ensure to read the [Release Notes](https://github.com/hexonet/whmcs-ispapi-registrar/releases) carefully before Upgrading! Our Release numbers follow [semantic versioning](https://semver.org/) and thus we follow the version syntax: MAJOR.MINOR.PATCH.

You can always upgrade without worries if the PATCH or MINOR version have just changed.
If the MAJOR version has changed, check the release notes to avoid unexpected issues as a new MAJOR version comes always with breaking changes or at least with a new module behavior.

Follow the installations steps below and consider the provided release notes for the MAJOR version upgrade. In detail: if you're upgrading from 1.x.y to 4.x.y, ensure to check ALL major version release notes up to the version you're upgrading too. In this example, check the release notes for 2.0.0, 3.0.0 and 4.0.0.

If you're upgrading regularly and keeping all our modules / addons / widgets updated, you run in less upgrade effort than doing multiple major version number steps. You can add/subscribe  yourself to release notifications in our github repositories to get informed about new releases.

### Installation

Even though a `HEXONET` Module is shipped with WHMCS, we highly recommend downloading and installing our white label module `HEXONET/ispapi` which is the maintained version and providing you latest features and patches. Available for download [here](https://github.com/hexonet/whmcs-ispapi-registrar/releases).
* Download the ZIP archive and extract it to your HDD
* Copy the contents of folder e.g. `modules/registrars` to the appropriate/matching folder of your WHMCS instance `modules/registrars`.

For non-technicians the above step covers in detail:
1. Navigate to the extracted folder of that zip archive. Go into that folder.
2. Below that sub folder, you again find a sub folder named `modules`. Go into that folder.
4. Below that sub folder, you again find a sub folder named `registrars`. Go into that folder.
5. Here you'll find a subfolder named `ispapi`. Copy that folder into the sub folder `/modules/registrars` of your WHMCS installation.

For cPanel users: Use [this video](https://www.youtube.com/watch?v=SNtldWg_0gY) on how to upload and extract a ZIP archive using your cPanel. Use [this video](https://www.youtube.com/watch?v=T7OYIOwyWvU) on how to find the `public_html` folder in your cPanel. In there you'll find a subfolder `gwcorp` or `whmcs` containing again a subfolder `modules` and then the subfolder `registrars`. Please copy the above mentioned folder of our zip archive into that folder.

For non cPanel users: check location `/var/www/whmcs` (default path) or eventually `/var/www/html/whmcs`.

![](https://user-images.githubusercontent.com/229425/84744751-edb09180-afb3-11ea-91b4-7e939fcc5995.png)
![](https://user-images.githubusercontent.com/229425/84744787-f739f980-afb3-11ea-9e9e-0c1961eaa58f.png)

**NOTE: If you're upgrading** - please first delete the `modules/registrars/ispapi` folder in your WHMCS instance first.


Note: Feel free to add yourself as Watcher to that github repository by clicking on the `Watch` button at the top of the page and then choose `Releases Only`.
We are aware of that installation and upgrade effort of our module is something we need to minimize. We have projects in queue to achieve that and to cover a lot more.
If you already used the HEXONET Registrar Module, read [here](https://github.com/hexonet/whmcs-ispapi-registrar/wiki/Start-selling-domains-with-HEXONET-&-WHMCS#migrating-from-the-hexonet-module-to-the-ispapi-module) on how to migrate to the ISPAPI Registrar Module.

**Documentation is also included in the Module Package for offline reading.**

## Additional Modules

Find a list of further addons and widgets we offer [here](https://www.hexonet.net/en/resellers/integration#whmcs).
These are **not** mandatory to get started, but still we want to point you to them for later reference.

## Registrar Module Configuration

Now, navigate in your WHMCS instance to `Setup > Products/Services > Domain Registrars`.
There, ensure to have the `HEXONET` module **deactivated**.
Find the `HEXONET/ispapi` Module in the list and activate it. If you're not able to find that Module in the list, something went wrong with the Module Installation - please check this part again please.

![configuration](https://user-images.githubusercontent.com/229425/93332218-cf139e00-f821-11ea-8fd6-ee11d058fea3.png)

Now, configure this Module by entering your credentials (OT&E or LIVE System Account).
Activate `TestMode` by activating the checkbox in case you want to use the OT&E System - just ensure you don't mix it up with LIVE System Credentials or vice versa.

Activate `Automatic Transfer Lock` setting by using the appropriate checkbox to ensure outgoing transfers can't be initiated in ease. We suggest that setting not because it could be better for us as registrar - it helps securing your domain names from getting transferred out in ease.

Activate `Automatic NS Update` setting in case you want our module to update domain's nameservers automatically after successful transfer. Just a little note: WHMCS itself by default suggests your configured default nameservers. This setting will automatically update the nameservers after successful transfer without knowing if the customer set these nameservers or if WHMCS did it. Removing all nameservers from input fields in step Configure in WHMCS' Shopping Cart won't change anything as WHMCS keeps then using the default nameservers. So, be aware of that design issue of WHMCS for Transfer Orders when using that feature. Read [FAQ Entry #25](https://github.com/hexonet/whmcs-ispapi-registrar/wiki/FAQs#25-nameservers-not-updated-after-transfer) for more details.

At `IRTP (Inter-Registrar Transfer Policy)` setting, we suggest using `Option 1` to activate the default WHMCS way of the IRTP integration. Find further details documented below.

If you want to offer secure DNS / DNSSEC / Secure DNS, feel also free to activate the checkbox `Offer DNSSEC / Secure DNS`. Find further details documented [here](https://github.com/hexonet/whmcs-ispapi-registrar/wiki/Start-selling-domains-with-HEXONET-&-WHMCS#nameservers--dns-management).

If you want to offer our Web Apps to your customers, activate the `Offer Web Apps` checkbox. Find further details documented below.

Now, press Save and voilà. If you're getting a green message - you're connected. Otherwise, you have to investigate further as described [here](https://github.com/hexonet/whmcs-ispapi-registrar/wiki/FAQs#49-login-failed-in-registrar-module).

### Domain Contact Verification / Inter-Registrar Transfer Policy (IRTP)

It governs the domain name transfers between ICANN registrars. The IRTP includes changes to domain ownership. Small changes to a domain name’s registrar first name, last name, organization, and email address trigger the validation process.

Have a further read about IRTP [here](https://wiki.hexonet.net/wiki/IRTP).

IRTP handling is supported in WHMCS since version 7.6. We have adapted our ISPAPI registrar module to support this accordingly.

We have introduced two options in the registrar module configuration settings. (`<WHMCS admin area> Setup > Products/Services > Domain Registrars > ISPAPI > Configure`)

     Options One: Check to act as Designated Agent for all contact changes. Ensure you understand your role and responsibilities before checking this option.
     Options Two: Check to use IRTP feature from our API.

#### Option One

This is the default and suggested setting.
By checking this option you will be automatically acting as Designated Agent(DA) for the new and old registrant.
Our registrar module confirms the DA status by sending the following additional domain fields automatically with the TradeDomain command:

            "X-CONFIRM-DA-OLD-REGISTRANT" => 1,
            "X-CONFIRM-DA-NEW-REGISTRANT" => 1

Read more [here](https://docs.whmcs.com/Domain_Contact_Verification) about IRTP handling via WHMCS.

Note: Ensure to have the "gTLD Inter-Registrar Transfer Policy" settings deactivated/removed in our [control panel](https://account.hexonet.net/token=qYDCIxFn/#/domain-admin). If you haven't configured this in the past, no need to worry. 

#### Option Two

In order to handle the IRTP process over our API, you have to obtain verifiable DA (Designated Agent) status to act on behalf of the new registrant of a domain name.

* navigate on the [control panel](https://account.hexonet.net/token=qYDCIxFn/#/domain-admin): `Reseller Controls > Product Settings > Domain Settings`. Under the "gTLD Inter-Registrar Transfer Policy" section first read the terms, implement the legal changes, and finally verify your Designated Agent status and your wish to alter the ModifyDomain command for IRTP compliance.

* Whenever your customer evokes a material change of registrant, the Reseller must submit the change as the DA for the new registrant.

* The prior (old) registrant will always be sent an authorization email, and they will have fourteen (14) days to confirm the change.

* The opt-out of the sixty (60) transfer lock is enabled for module Resellers by default. However, if a Reseller wishes to opt-IN (disable the automatic opt-out) to the registrar transfer lock so that they can immediately process Change of Registrant requests with added security (for Change of Registrant when email addresses are not working), resellers can simply enable the checkbox stating "Disable the automatic opt-out. Registrant changes are processed in realtime, but domains will also get transfer-locked for 60 days. Dependant on fallback being enabled.

### Web Apps Support

This feature can be enabled in the Registrar Module configuration. When enabled, your customers can connect Web Apps to their domains in case the related DNSZone is managed by HEXONET (Active Addon `DNS Management`).
For now, we only have integrated `G Suite`, just let us know if further Web Apps are of high demand for you. Here the ones HEXONET in general supports on API-side: [Web Apps](https://www.hexonet.net/products/webapps).

Here some impressions:
![Web App Overview](https://user-images.githubusercontent.com/229425/88299287-7b457680-cd02-11ea-912f-61623d72c265.png)
![Web App Connecting](https://user-images.githubusercontent.com/229425/88299417-9dd78f80-cd02-11ea-8fd5-91770c61887b.png)
![Web App Disconnecting](https://user-images.githubusercontent.com/229425/88299483-b34cb980-cd02-11ea-87a2-290248002272.png)

## WHMCS to provide Admin/Tech/Billing contact data
Navigate to `Setup > General Settings > Domains` and activate the checkbox `Use Clients Details` or alternatively configure the input fields directly after that checkbox accordingly. This configures WHMCS to provide the appropriate contact data in the Domain Registration Process.
If not configured, a registration attempt may fail as some of the Registries defined one or more such contacts as mandatory.

## Importing Prices

For WHMCS < 7.10: Check our [Pricing Importer AddOn](https://github.com/hexonet/whmcs-ispapi-pricingimporter).

For WHMCS >= 7.10: Use the [Registrar TLD Sync](https://docs.whmcs.com/Registrar_TLD_Sync) feature which you can find in the menu Utilities. Read our [FAQ entry 61](https://github.com/hexonet/whmcs-ispapi-registrar/wiki/FAQs#61-import-prices-with-currency-conversions-and-promotions) for details on that feature and [FAQ entry 55](https://github.com/hexonet/whmcs-ispapi-registrar/wiki/FAQs#55-do-you-support-tld--pricing-sync-mechanism-shipped-with-whmcs-710).

Both ways support import of IDN TLDs. WHMCS supports IDN TLD Import in `Registrar TLD Sync` since WHMCS 8 our module did allow IDN TLD import already earlier.

NOTE: The Pricing Importer AddOn is marked as deprecated since a while, we highly suggest to upgrade your WHMCS Software and to start with the `Registrar TLD Sync` feature.

## Internationalized Domain Name (IDN) Support

In order to support IDN domains (e.g. v-8.ευ or موقع.وزارة-الاتصالات.مصر), it is required to activate the ‘Allow IDN Domains’ option in the WHMCS Admin area under:

`Setup > General Settings > Domains > Allow IDN Domains`

NOTE: Even though IDN Domains were just officially fully supported since [WHMCS 8](https://docs.whmcs.com/International_Domain_Names), our module is already capable of IDN handling for earlier WHMCS versions.

## Nameservers & DNS Management

If you want to use DNS, URL or Email forwarding, domains must resolve to the ISPAPI nameserver cluster (**ns1.ispapi.net, ns2.ispapi.net, ns3.ispapi.net**).

You can enter them in `Setup > General Settings > Domains` as **Default Nameservers** for your customers:

![nameservers](https://www.hexonet.net/files/whmcs/registrar/nameservers.png)

You can also create your own nameserver hostnames and use them, as long as they are registered and resolve to the correct IP addresses.

If you plan to use HEXONET's DNS, ensure to activate checkbox `DNS Management` for the appropriate TLDs in the Domain Pricing Section of WHMCS (System Settings > Domain Pricing).

![dnsmanagement](https://user-images.githubusercontent.com/229425/91321508-fcd76b00-e7be-11ea-82fd-89c070777e73.png)

When registering a domain name, a checkbox for this Domain Addon will then be offered to your customers. When used, it finally allows managing resource records for that domain name over WHMCS.

![shoppingcartdns](https://user-images.githubusercontent.com/229425/91323238-f4802f80-e7c0-11ea-9522-0e092bf24bbc.png)

NOTE: If you plan to offer .DK Domains, please ensure to have your custom nameservers registered at DK Hostmaster first. Read [here](https://wiki.hexonet.net/wiki/DK#Nameserver_Validation).

### White-label DNS

If you want to use your own branded nameservers, but our DNS behind the scenes, modify the A resource records of your custom nameservers to point to our nameserver ip addresses. You can find out our ip addresses by: `ping ns1.ispapi.net`, `ping ns2.ispapi.net` and `ping ns3.ispapi.net`.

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

In order to activate this feature, within the WHMCS Admin area, go to

`Setup > Products/Services > Domain Registrars > ISPAPI`

and activate the **DNSSEC** checkbox.

In the domain details, a new “DNSSEC Management” section will be displayed.
This feature allows your customers to add DS and KEY records and set the maxSigLife.

![dnssec](https://www.hexonet.net/files/whmcs/registrar/dnssec_management_support.png)

## Additional domain fields

The registration of some domain extensions requires sometimes additional domain fields (e.g. Legal Type and CIRA Agreement for .CA domain).

In order to provide this additional fields on the registration page and map them with our module, you have to  inject our HEXONET specific configuration in the **$additionaldomainfields** array.

> Prior to WHMCS 7.0, this file was located at /includes/additionaldomainfields.php

> From WHMCS 7.0 on, to add new additional domains fields, create a new file named additionalfields.php within the /resources/domains/ directory.

### HEXONET's additional domain fields ###

If you want to customize an additional domain field configuration, just copy the code of the appropriate domain extension out of [our sample file](https://raw.githubusercontent.com/hexonet/whmcs-ispapi-registrar/master/registrars/ispapi/additionaldomainfields_sample.php) and add it into the above mentioned file.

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

## Automation Settings / Cron Jobs

FYI: When installing WHMCS 7.6 and above, it is already enabled by default - you can skip this section then.

WHMCS comes with some background automation scripts that allow to synchronize data like expiry date and the domain status / transfer status with the one in the registrar system. Ensure to have the WHMCS [Post Installation Steps covered](https://docs.whmcs.com/Installing_WHMCS), especially the [Automation Settings](https://docs.whmcs.com/Automation_Settings) chapter.

Find [here](https://docs.whmcs.com/Domain_Synchronisation) on how to set the **Domain Synchronization** up.

If it is necessary for any reason, you can trigger the domain synchronization also manually from command line:

`/usr/bin/php -q $YOUR_WHMCS_CRONS_PATH/cron.php do --DomainStatusSync` (domain status sync)
`/usr/bin/php -q $YOUR_WHMCS_CRONS_PATH/cron.php do --DomainTransferSync` (domain transfer status sync)

... where `$YOUR_WHMCS_CRONS_PATH` is the path to the cron script folder of your WHMCS instance.

Find [here](https://docs.whmcs.com/Crons) the full technical chapter about WHMCS Crons and their Options as reference.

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

### Search example

![search_example](https://www.hexonet.net/files/whmcs/registrar/search_example.png)

## [Optional] Install our High Performance DomainChecker Module

The ISPAPI High Performance DomainChecker Module enables extremely fast domain availability checks utilizing HEXONET's registrar API. Further more, this module also allows the reseller to sell lucrative premium domain names. Follow [this guide](https://github.com/hexonet/whmcs-ispapi-domainchecker/blob/master/README.md) to get it up and running. **Documentation is included in the DomainChecker Module Package**.

![ispapi domainchecker](https://www.hexonet.net/files/whmcs/domainchecker/v10/ca_800px_lossy.gif)

# Domain Name WHOIS Privacy

The registrar module fully supports the WHOIS Privacy service WHOISTRUSTEE.com:

![whoistrustee](https://www.hexonet.net/files/whmcs/registrar/whois_trustee.gif)

Support for WHOIS Privacy (aka ID Protection in WHMCS) been integrated into two ways:

**Support for the new WHMCS 'toggle ID protection' functionality**

Whenever the ID protection flag gets enabled or disabled in the WHMCS Admin area, the module synchronizes the new protection status to the domain.

This functionality is compatible with the WHMCS API “domaintoggleidprotect” call.

> If the ID Protection flag gets disabled in the Admin area, clients will not be able to re-enable WHOIS Privacy themselves, but it can only be re-enabled by an admin!

## Client area WHOIS Privacy management

The registrar module registers a new client area function, which will only be visible when using a template that's compatible with the new WHMCS 5 default one.

In the `Management Tools` section of a domain that got ID Protection enabled, there's a new item called `WHOIS Privacy`.

![whois_privacy_management](https://www.hexonet.net/files/whmcs/registrar/whois_privacy_management.png)

Using that new function, a client can verify the current protection status, and enable or disable it automatically.

The new WHOIS Privacy page looks as follows (protection is enabled in the example):

![whois_privacy_page](https://www.hexonet.net/files/whmcs/registrar/whois_privacy_page.png)

# Specials

## UTF-8 Support

For **WHMCS < 5**, if the system charset for WHMCS is set to utf8, the ISPAPI module will enable some workarounds to support UTF-8 for domain registrations, transfers, and contact updates.

For **WHMCS >= 5**, it uses the original unmodified parameters as provided by the system.

**WHMCS >= 6** decided to strip the umlauts in domain names and contacts. This module is able to fix this issue and will keep the umlauts.

In any case, the module is able to handle umlauts and special characters in whois data, as long as the respective registry supports it.

For registries that don't support umlauts, some characters will be mapped automatically, e.g. é to e, ö to oe and so on.

## WHOIS Servers Configuration

WHMCS comes with a default configuration that is not covering all TLDs. We started gathering such cases, feel free to copy the contents of our [sample configuration file](https://raw.githubusercontent.com/hexonet/whmcs-ispapi-registrar/master/registrars/ispapi/sample_whois.json) to the [whois.json override file](https://docs.whmcs.com/WHOIS_Servers#Customising_WHOIS_Servers). Ensure the final json format is valid using [jsonlint.com](https://jsonlint.com)!

## .CA Registrant WHOIS Privacy

The new WHOIS Privacy page for .CA domain names looks as follows (protection is enabled in the example):

![ca_whois_privacy](https://www.hexonet.net/files/whmcs/registrar/ca_registrant_whois_privacy.png)

## .CA Change of Registrant

The Change of Registrant page for .CA domain names are available under the Management Tools of a .CA domain.

## .IT .CH .SE .SG .LI Change of Registrant

The change of Registrant of these TLDs requires a special procedure called TRADE. This function is available under the Management Tools of the domain.

## .SWISS Registrations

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

# Securing your HEXONET Account

In order to secure your WHMCS installation, we recommend creating a role user only dedicated for WHMCS.
This role user will only be able to execute the white-listed commands.

## API Commands to white-list

Here the list of commands ordered by whmcs module, that you need to whitelist - see next section where to paste them.

### ALL our modules

The below list covers all commands you need for all our modules except the deprecated pricing importer addon. It also includes commands you need to also login HEXONET's own frontend / Control Panel using that user role.

```
AddDomain():ALLOW
AddDomainApplication():ALLOW
AddNameserver():ALLOW
CheckAuthentication():ALLOW
CheckAuthorization():ALLOW
CheckDomains():ALLOW
CheckDomainTransfer():ALLOW
ConvertIDN():ALLOW
CreatePremiumDNS():ALLOW
CreateSSLCert():ALLOW
DeleteDomain():ALLOW
DeleteNameserver():ALLOW
DENIC_CreateAuthInfo1():ALLOW
EndSession():ALLOW
ExecuteOrder():ALLOW
GetEnvironment():ALLOW
GetUserIndex():ALLOW
ModifyContact():ALLOW
ModifyDomain():ALLOW
ModifyNameserver():ALLOW
ModifyUserPassword():ALLOW
PayDomainRenewal():ALLOW
PayPremiumDNSRenewal():ALLOW
PushDomain():ALLOW
QueryDNSZoneRRList():ALLOW
QueryDNSZoneStats():ALLOW
QueryDomainList():ALLOW
QueryDomainOptions():ALLOW
QueryDomainPendingRegistrantVerificationList():ALLOW
QueryDomainRepositoryInfo():ALLOW
QueryDomainSuggestionList():ALLOW
QueryDomainWhoisInfo():ALLOW
QueryEnvironmentList():ALLOW
QueryObjectList():ALLOW
QueryObjectLogList():ALLOW
QueryOrderList():ALLOW
QuerySSLCertDCVEmailAddressList():ALLOW
QueryUserObjectStatistics():ALLOW
ParseSSLCertCSR():ALLOW
RenewDomain():ALLOW
RequestDomainAuthInfo():ALLOW
ResendDomainTransferConfirmationEmails():ALLOW
ResendSSLCertEmail():ALLOW
SetEnvironment():ALLOW
StartSession():ALLOW
StatusAccount():ALLOW
StatusContact():ALLOW
StatusDNSZone():ALLOW
StatusDomain():ALLOW
StatusDomainApplication():ALLOW
StatusDomainTrade():ALLOW
StatusDomainTransfer():ALLOW
StatusObjectLog():ALLOW
StatusPremiumDNS():ALLOW
StatusRoleUser():ALLOW
StatusSSLCert():ALLOW
StatusUser():ALLOW
TradeDomain():ALLOW
TransferDomain():ALLOW
UpdateDNSZone():ALLOW
UpgradePremiumDNS():ALLOW
```

Commands you need to login for our HEXONET frontend / Control Panel. Of course you can exclude the below commands, but note that some of them are also required for some of our modules, so double check first before simply excluding them.

```
GetUserIndex():ALLOW
GetEnvironment():ALLOW
SetEnvironment():ALLOW
QueryEnvironmentList():ALLOW
StatusUser():ALLOW
CheckAuthorization():ALLOW
StatusAccount():ALLOW
StartSession():ALLOW
EndSession():ALLOW
StatusRoleUser():ALLOW
ModifyUserPassword():ALLOW
```

### whmcs-ispapi-premiumdns

Commands for our [Premium DNS Add-on](https://github.com/hexonet/whmcs-ispapi-premiumdns):

```
CreatePremiumDNS():ALLOW
ModifyDomain():ALLOW
PayPremiumDNSRenewal():ALLOW
QueryDNSZoneStats():ALLOW
QueryDomainRepositoryInfo():ALLOW
StatusDomain():ALLOW
StatusDNSZone():ALLOW
StatusPremiumDNS():ALLOW
StatusUser():ALLOW
UpdateDNSZone():ALLOW
UpgradePremiumDNS():ALLOW
```
### whmcs-ispapi-pricingimporter

Commands for our [Pricing Importer Add-on](https://github.com/hexonet/whmcs-ispapi-pricingimporter) (deprecated as of the `Registrar TLD Sync` feature available since WHMCS 7.10):
```
CheckAuthentication():ALLOW
QueryUserClassList():ALLOW
StatusUser():ALLOW
StatusUserClass():ALLOW
```

### whmcs-ispapi-registrar

Commands for our [Registrar Module](https://github.com/hexonet/whmcs-ispapi-registrar):

```
AddDomain():ALLOW
AddDomainApplication():ALLOW
AddNameserver():ALLOW
CheckAuthentication():ALLOW
CheckDomains():ALLOW
CheckDomainTransfer():ALLOW
ConvertIDN():ALLOW
DeleteDomain():ALLOW
DeleteNameserver():ALLOW
DENIC_CreateAuthInfo1():ALLOW
GetEnvironment():ALLOW
ModifyContact():ALLOW
ModifyDomain():ALLOW
ModifyNameserver():ALLOW
PayDomainRenewal():ALLOW
PushDomain():ALLOW
QueryDNSZoneRRList():ALLOW
QueryDomainList():ALLOW
QueryDomainOptions():ALLOW
QueryDomainPendingRegistrantVerificationList():ALLOW
QueryDomainSuggestionList():ALLOW
QueryObjectList():ALLOW
QueryObjectLogList():ALLOW
RenewDomain():ALLOW
RequestDomainAuthInfo():ALLOW
ResendDomainTransferConfirmationEmails():ALLOW
SetEnvironment():ALLOW
StatusAccount():ALLOW
StatusContact():ALLOW
StatusDNSZone():ALLOW
StatusDomain():ALLOW
StatusDomainApplication():ALLOW
StatusDomainTrade():ALLOW
StatusDomainTransfer():ALLOW
StatusObjectLog():ALLOW
StatusUser():ALLOW
TradeDomain():ALLOW
TransferDomain():ALLOW
UpdateDNSZone():ALLOW
```

### whmcs-ispapi-domainimport

Commands for our [Domain Importer Add-on](https://github.com/hexonet/whmcs-ispapi-domainimport):

```
QueryDomainList():ALLOW
```

### whmcs-ispapi-backorder

Commands for our [Drop-Catching / Domain Backordering Add-on](https://github.com/hexonet/whmcs-ispapi-backorder):

```
AddDomainApplication():ALLOW
CheckAuthentication():ALLOW
```

### whmcs-ispapi-domainchecker

Commands for our [High Performance Domain Checker Add-on](https://github.com/hexonet/whmcs-ispapi-domainchecker):

```
CheckAuthentication():ALLOW
CheckDomains():ALLOW
ConvertIDN():ALLOW
QueryDomainSuggestionList():ALLOW
QueryDomainWhoisInfo():ALLOW
```

### whmcs-ispapi-ssl

Commands for our [SSLCert Add-on](https://github.com/hexonet/whmcs-ispapi-ssl):

```
CheckAuthentication():ALLOW
CreateSSLCert():ALLOW
ExecuteOrder():ALLOW
ParseSSLCertCSR():ALLOW
QueryOrderList():ALLOW
QuerySSLCertDCVEmailAddressList():ALLOW
ResendSSLCertEmail():ALLOW
StatusSSLCert():ALLOW
StatusUser():ALLOW
```

### whmcs-ispapi-widget-account

Commands for our [Account Widget](https://github.com/hexonet/whmcs-ispapi-widget-account):

```
QueryUserObjectStatistics():ALLOW
StatusAccount():ALLOW
```

### whmcs-ispapi-widget-modules

Commands for our [Account Widget](https://github.com/hexonet/whmcs-ispapi-widget-modules):

Nothing to white-list!

## Create a restrictive role user

* Login to the Hexonet [Control Panel](https://account.hexonet.net)
* Click on your username (top right)
* Click on 'Settings', click on 'Share Access' from the dropdown menu
* Create a new role user by clicking on "New Role User"
* Fill in the necessary input fields:

            Role ID: whmcs 
            Password: ********** 
            Default Access: Deny 
            Status: Active 

* Copy and paste the your desired commands from previous section into the "Access Control" section. Please remove **any** default commands listed in that textarea first.
* [Optional] Continue to the "IP Restrictions" step and enter the outgoing ip address of your server (that runs your WHMCS instance)
* Login to your WHMCS Backend and replace your Hexonet username with your role user.

_(If your Hexonet username is "customer1" and your role user is "whmcs" you have to use the login like this: customer1!whmcs)_


FYI: Further documentation about securing your WHMCS installation, can be found in the `Post Installation Suggested Steps` section of the [WHMCS Installation Guide](https://docs.whmcs.com/Installing_WHMCS#Post_Installation_Suggested_Steps).

## Activate 2-Factour Authentication (2FA)

WHMCS itself does **not** support using 2-Factor Authentication for Registrar Modules. So having 2FA activated for your user and using it in WHMCS simply does **not** work. If you've set up a restrictive role user as described above and you're using that one in your registrar configuration, then you can activate 2FA for your account (!!!not for your restrictive role user!!!).

You can activate 2FA by logging in to our control panel ([OT&E](https://account-ote.hexonet.net), [LIVE](https://account.hexonet.net)). Then click on your user name at the top right of the page and then navigate to `Settings > Security`. There, click on `2-Factor Authentication` and follow that wizard.

If you lost your 2FA device / code generator, contact our support - see the footer of this page.

## Activate IP Restrictions

You can activate IP Restrictions for both: your account and the above described role user. Find instructions on how to do that for the restrictive role user as described [here](https://github.com/hexonet/whmcs-ispapi-registrar/wiki/Start-selling-domains-with-HEXONET-&-WHMCS#create-a-restrictive-role-user).

You can do that for your account by logging in to our control panel ([OT&E](https://account-ote.hexonet.net), [LIVE](https://account.hexonet.net)). Then click on your user name at the top right of the page and then navigate to `Settings > Security`. There, click on `IP Restrictions` and follow that wizard.

IMPORTANT: If you're doing something wrong here, like just white-listing your internal server ip address instead of the outgoing one or not white-listing the ip address you are currently using yourself, you might no longer be able to login. It is also possible to add there ip address ranges. We suggest to have someone of your administrative team helping with that to ensure the correct ip addresses being white-listed. If you run into trouble or need help, contact our support - see the footer of this page.

# Final steps

As the HEXONET system is a pre-paid system, you have to add funds to your account to be able to order products and services. For doing this login in to the HEXONET Control Panel [LIVE System](https://account.hexonet.net/)). Click on your account name at the top right and then press the button `Add Funds`. If you need funds to be added to your [OT&E Account](https://account-ote.hexonet.net), [let us know](https://hexonet.support/).

# Support

If you cannot find here what you're looking for or if need further assistance, feel free to contact our technical support and we will be happy to assist you. Find the contact us link below in the page footer.
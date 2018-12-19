## Installation

Copy all files from the install/ subdirectory to your Blesta directory, while keeping the folder structure intact. 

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

IMAGE

> **Make sure that the account you are using is set to renewal mode AUTOEXPIRE in your Control Panel, otherwise domains might be renewed without being paid for by the customer**

## Nameservers

If you want to use DNS, URL or Email forwarding, domains must resolve to the ISPAPI nameserver cluster (**ns1.ispapi.net, ns2.ispapi.net, ns3.ispapi.net**).

You might want to enter them in `Setup > General Settings > Domains` as **Default Nameservers** for your customers:

IMAGE

You can also create your own nameserver hostnames and use them, as long as they are registered and resolve to the correct IP addresses. 

## Cronjob configuration

In order to have your WHMCS always synchronized with our systems, you should make sure to run the WHMCS Domain Sync at least once per day: 

`php -q $YOUR_WHMCS_ROOT/crons/domainsync.php`

More information about the Domain Sync can be found here:

http://docs.whmcs.com/Domains_Tab#Domain_Sync_Enabled

## Widget activation

If you would like to keep your HEXONET WHMCS modules up to date, you should activate the “Hexonet” widget which will display a message with a download link as soon as a new version is available.

To activate it, go in `Setup > Staff Management > Administrator Roles` select your administrator role and activate the “Hexonet” widget.

IMAGE

## Additional domain fields

The registration of some extensions requires sometimes additional domain fields. (e.g. Legal Type and CIRA Agreement for .CA domain)

In order to provide this additional fields on the registration page and map them with our module you have to extend the **$additionaldomainfields** array.

> Prior to WHMCS 7.0, this file was located at /includes/additionaldomainfields.php

> From WHMCS 7.0 on, to add new additional domains fields, create a new file named additionalfields.php within the /resources/domains/ directory.

Our module supports the following config fields: **Ispapi-Name**, **Ispapi-Options**, **Ispapi-Replacements**, **Ispapi-IgnoreForCountries**, and **Ispapi-Eval**.

    *  **Ispapi-Name** (string): Name of the parameter in Ispapi 

    *  **Ispapi-Options** (string): Comma-separated list of parameter values, the order must match the ones in **Options**. The mapping of values from **Options** to **Ispapi-Options** is stored in **Ispapi-Replacements**

    *  **Ispapi-Replacements** (array): If the parameter value is a valid key of this array, it gets replaced by the respective value. Indirect use via Ispapi-Options is preferred, direct use makes sense to map older values for backward compatibility.

    *  **Ispapi-Eval** (string): PHP code to execute, the parameter value after all replacements is stored in $value 

In our module, you will find a file named “additionaldomainfields_sample.php” containing a lot of preconfigured extensions running with our systems. (updated on a regular basis) This file will assist you configuring the WHMCS additional domain fields.

Examples:

> // Maps the "Application Purpose" value on the Ispapi parameter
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

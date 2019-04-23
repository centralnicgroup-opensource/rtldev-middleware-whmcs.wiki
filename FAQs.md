1. **I am unable to register special domains like .ca, .de, .it, etc,. Your API gives an error message: Missing required information. How can I solve this issue and be able to register domains?**

* To learn about special cases of any TLD, you can search for it on our wiki and read the document: [wiki](https://wiki.hexonet.net/wiki/Main_Page)
* In order to see the reason for your failed domain registration, navigate on your WHMCS admin area > Utilities > Logs > Module Log. Make sure that you have already Enabled debug logging.   
* These special TLDs require some extra information to register them. The extra information here called additional fields. We ship sample additional fields with our ISPAPI registrar module's installation folder. The file name is 'additionaldomainfields_sample.php'. In this file, you will find additional fields for all possible TLDs. You can simply copy the required code from this file and paste it in another file 'additionalfields.php' under the path: <your whmcs>/resources/domains/. **You should create this 'additionalfields.php' file in your system, if does not exist yet in your system**. 
* To have quick access for the additional fields you can have a look [here](https://github.com/hexonet/whmcs-ispapi-registrar/blob/master/registrars/ispapi/additionaldomainfields_sample.php)
* **IMPORTANT NOTE** : There is another file called `dist.additionalfields.php` under the path <your whmcs>/resources/domains/. **DO NOT** modify this file. It comes by default with your WHMCS installation.

**Hints:**
* Sometimes it can happen that one can forget to put the required code in between the php tags in the file additionalfields.php. 

    example: `<?php .......your code ...... ?>`
* Make sure the file name is exactly `additionalfields.php`
# How to secure your WHMCS installation

In order to secure your WHMCS installation, we recommend creating a role user only dedicated for WHMCS.
This role user will only be able to execute the WHMCS needed commands.

**Let's create this role user:**

* Login to the Hexonet [Control Panel](https://account.hexonet.net)
* Click on your username (top right)
* Click on 'Settings', click on 'Share Access' from the dropdown menu
* Create a new role user by clicking on "New Role User"
* Fill in the necessary input fields:

            Role ID: whmcs 
            Password: ********** 
            Default Access: Deny 
            Status: Active 

* Copy and paste the following block of commands in the "Access Control" section:

Please remove **any** default commands listed in the Control Panel input field. We recommend using only the  commands listed [here](https://github.com/hexonet/whmcs-ispapi-registrar/wiki/Usage-Guide#using-restrictive-role-user). e.g.

            CheckDomains():ALLOW
            CheckAuthentication():ALLOW 
            QueryDomainSuggestionList():ALLOW
            AddDomain():ALLOW

* Continue to the "IP Restriction" step and enter the IP of your server (which contains your WHMCS installation)
* Login to your WHMCS Backend and replace your Hexonet username with your role user.

_(If your Hexonet username is "customer1" and your role user is "whmcs" you have to use the login like this: customer1!whmcs)_

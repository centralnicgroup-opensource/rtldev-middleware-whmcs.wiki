# How to secure your WHMCS installation

In order to secure your WHMCS installation, we recommend creating a role user only dedicated for WHMCS.
This role user will only be able to execute the WHMCS needed commands.

**Let's create this role user:**

    Login to the Hexonet Control Panel
    Click on your username
    Click on 'Settings', click on 'Share Access' from the dropdown menu
    Create a new role user by clicking on "New Role User"
    Fill in the necessary input fields:

            Role ID: whmcs 
            Password: ********** 
            Default Access: Deny 
            Status: Active 

    Copy and paste the following block of commands in the "Access Control" section:
    Please remove any default commands listed in the Control Panel input field. We recommend using only the following commands.
### Manual Steps to Create a 3-NIC F5 BIG-IP Device
1. Grab image from the Azure marketplace and deploy the VM. 
2. Disable the 1-nic autoconfiguration feature.
>`modify sys db provision.1nicautoconfig value disable`
3. Create to be attached NICs manually.
3. De-allocate your VM and attach NICs, take note of ordering.
4. Start the VM and you are good to go.
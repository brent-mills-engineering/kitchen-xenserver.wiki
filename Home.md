## Welcome to the kitchen-xenserver wiki! ##

### GETTING STARTED ###

1. [Build and install the kitchen-xenserver gem.](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Build-and-install)
2. [Modify your cookbook's Gemfile.](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Modify-your-cookbook's-Gemfile)
3. [Modify your cookbook's chef.json file.](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Modify-your-cookbook's-chef.json-file)
4. [Set Up Kitchen Xenserver for DHCP](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Set-Up-Kitchen-Xenserver-for-DHCP)
5. [Modify your cookbook's .kitchen.yml file (For DHCP).](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Modify-your-cookbook's-.kitchen.yml-file-(DHCP))
6. [Modify your cookbook's .kitchen.yml file (For Static IPs).](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Modify-your-cookbook's-.kitchen.yml-file)
  * [Keep .kitchen.yml free of sensitive data.](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Keep-.kitchen.yml-Clean-(No-Sensitive-Data))
7. [Use kitchen to create test VM on Xenserver](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Use-kitchen-to-create-test-VM-on-Xenserver)

***

### TROUBLESHOOTING ###

1. [Retain SSH access after initial Chef run.](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Retain-SSH-Access-After-Initial-Chef-Run)
2. [Resolve Failed Converge / Verify on Jenkins](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Failed-Converge---Verify-via-Jenkins)

***

### CONTINUOUS INTEGRATION ###

1. [Continuous Integration with Chef, Test Kitchen, and Jenkins.](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Use-kitchen-xenserver-for-CI-with-Jenkins)

### NOTES ###

1. As of version 0.3.1, "overwrite_vms" can be set either in your .kitchen.yml file (as "overwrite_vms"), or in your environment variables (as "OVERWRITE_VMS").  
  * When using Java Properties files in Jenkins to provide environment variables, do not place single quotes around "true" for "OVERWRITE_VMS".  Setting environment variables in direnv, etc. will properly parse out the single quotes.  Setting environment variables via a Java Properties file will result in the single quotes being read as part of the value.
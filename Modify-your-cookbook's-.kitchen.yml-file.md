Your cookbook's .kitchen.yml file passes configuration / test information to Kitchen Ci.

Modify your "driver" and "platforms" sections to match:

***

**DRIVER**
```ruby
driver:
  name: xenserver
```

***

**PLATFORMS** (substitute your own platform name.  This example was done using CentOS 6.6.)
```ruby
platforms:
  - name: centos-6.6
    driver:
      provider: Xenserver
```

***

The "driver_config" section is used to input environmental data used by the driver to create / manipulate VMs on your Xenserver instance:

```ruby
---
driver:
  name: xenserver

driver_config:
  xenserver_url: 'my_xenserver.my_company.internal'
  xenserver_username: 'my_xenserver.username'
  xenserver_password: 'my_xenserver.password'
  server_template: 'my_vm.template'
  server_name: 'my_test_kitchen_vm.name'
  ip_address: 'my_test_kitchen_vm.ip_address'
  hostname: 'my_test_kitchen_vm.ip_address/hostname' #This value must be DNS resolvable, or be a valid IP address for your VM
  username: 'my_test_kitchen_vm.username'
  password: 'my_test_kitchen_vm.password'

provisioner:
  name: chef_solo

platforms:
  - name: centos-6.6
    driver:
      provider: Xenserver
```

The driver_configs shown above must be set in order for the kitchen-xenserver driver to function successfully.  A breakdown of all required and optional configs is:

***VM CONFIGS***

| VARIABLE           | DESCRIPTION                                       | REQUIRED?      |
| ------------------ | ------------------------------------------------- | -------------- |
| server_name        | Desired VM name for VMs created by Test Kitchen.  | REQUIRED       |
| server_template    | Template from which VMs will be cloned.           | REQUIRED       |

***VM SSH CONFIGS***

| VARIABLE           | DESCRIPTION                                              | REQUIRED?      |
| ------------------ | -------------------------------------------------------- | -------------- |
| username           | SSH username for created VMs.                            | REQUIRED       |
| password           | SSH password for created VMs.                            | REQUIRED       |
| ip_address         | Static IP address for created VMs.                       | REQUIRED       |
| hostname           | DNS resolvable hostname (or IP address) for created VMs. | REQUIRED       |
| port               | SSH port for created VMs.                                | OPTIONAL       |
| ssh_timeout        | SSH timeout for created VMs.                             | OPTIONAL       |
| ssh_retries        | SSH retries for created VMs.                             | OPTIONAL       |

***XENSERVER CONFIGS***

| VARIABLE           | DESCRIPTION                                       | REQUIRED?      |
| ------------------ | ------------------------------------------------- | -------------- |
| storage_repo       | Desired storage repo to be used for created VMs.  | REQUIRED       |
| xenserver_url      | Xenserver IP Address.                             | REQUIRED       |
| xenserver_username | Xenserver Username.                               | REQUIRED       |
| xenserver_password | Xenserver Password.                               | REQUIRED       |


Your "suites" section  of your .kitchen.yml file should be built the same as it would be for any other driver.
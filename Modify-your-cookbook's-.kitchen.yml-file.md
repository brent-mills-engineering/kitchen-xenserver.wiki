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

A "driver_config" section will soon be added, making the full configuration look like:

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
  username: 'my_test_kitchen_vm.username'
  password: 'my_test_kitchen_vm.password'

provisioner:
  name: chef_solo

platforms:
  - name: centos-6.6
    driver:
      provider: Xenserver
```

Your "suites" section should be built the same as it would be for any other driver.
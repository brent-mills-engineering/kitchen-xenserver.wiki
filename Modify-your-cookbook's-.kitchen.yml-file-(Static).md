Your cookbook's .kitchen.yml file passes configuration / test information to Kitchen Ci.  For this article, I will focus only on the "driver", "driver_config", and "platforms" sections.

***

### DRIVER

The "driver" section tells Test Kitchen which driver to use when deploying VMs.  The default driver is Vagrant.  For our purposes, we will be using xenserver instead.

```ruby
driver:
  name: xenserver
```

***

### DRIVER_CONFIG

The "driver_config" section is used to input environmental data used by the driver to create / manipulate VMs on your Xenserver instance.  For this example, I will be hardcoding data directly into the driver_config section of .kitchen.yml.  For a tutorial of how to avoid checking in sensitive data in .kitchen.yml, see the article on how to [Keep .kitchen.yml Free of Sensitive Data](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Keep-.kitchen.yml-Clean-(No-Sensitive-Data)https://github.com/kaizoku0506/kitchen-xenserver/wiki/Modify-your-cookbook%27s-.kitchen.yml-file/_edit#)

```ruby
driver_config:
  overwrite_vms: 'true' # This is an optional setting that allows kitchen-xenserver to destroy and overwrite VMs with the same VM name.  This is useful when working with CI tools such as Jenkins as VMs can occasionally be left behind due to a failed build.  This should only be used with extreme caution.
  xenserver_url: 'my_xenserver.my_company.internal'
  xenserver_username: 'my_xenserver.username'
  xenserver_password: 'my_xenserver.password'
  storage_repo: 'my_xenserver_storage_repo'
  server_template: 'my_vm.template'
  server_name: 'my_test_kitchen_vm.name'
  hostname: 'my_test_kitchen_vm.ip_address/hostname' #This value must be DNS resolvable, or be a valid IP address for your VM.  This value is only needed if you will be using a static IP address.
  username: 'my_test_kitchen_vm.username'
  password: 'my_test_kitchen_vm.password'

```

The driver_configs shown above must be set in order for the kitchen-xenserver driver to function successfully.  A breakdown of all required and optional configs is:

**KITCHEN-XENSERVER CONFIGS**

| VARIABLE            | DESCRIPTION                                                                |
| ------------------- | -------------------------------------------------------------------------- |
| :overwrite_vms      | Allows kitchen-xenserver to overwrite existing VMs with the same hostname. |
| :created_vm         | Used by kitchen-xenserver to determine if a VM has been created.           |

**VM CONFIGS**

| VARIABLE            | DESCRIPTION                                       |
| ------------------- | ------------------------------------------------- |
| :server_name        | Desired VM name for VMs created by Test Kitchen.  |
| :server_template    | Template from which VMs will be cloned.           |

**VM SSH CONFIGS**

| VARIABLE            | DESCRIPTION                                              |
| ------------------- | -------------------------------------------------------- |
| :username           | SSH username for created VMs.                            |
| :password           | SSH password for created VMs.                            |
| :hostname           | DNS resolvable hostname (or IP address) for created VMs. |
| :port               | SSH port for created VMs.                                |
| :ssh_timeout        | SSH timeout for created VMs.                             |
| :ssh_retries        | SSH retries for created VMs.                             |

***XENSERVER CONFIGS***

| VARIABLE           | DESCRIPTION                                       | REQUIRED?      |
| ------------------ | ------------------------------------------------- | -------------- |
| storage_repo       | Desired storage repo to be used for created VMs.  | REQUIRED       |
| xenserver_url      | Xenserver IP Address.                             | REQUIRED       |
| xenserver_username | Xenserver Username.                               | REQUIRED       |
| xenserver_password | Xenserver Password.                               | REQUIRED       |

***

### PLATFORMS

Test Kitchen has the ability to run against multiple platforms (CentOS, Ubuntu, etc.) from a single .kitchen.yml file.  For the purposes of this article, I am using "centos-6.6" as my platform.

```ruby
platforms:
  - name: centos-6.6
    driver:
      provider: Xenserver
```

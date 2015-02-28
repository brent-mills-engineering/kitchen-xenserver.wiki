It is a good idea to avoid checking any sensitive data (IPs, credentials, etc.) into your repos.

To keep your .kitchen.yml file devoid of such data, use the following:

### INSTALL DIRENV

This isn't necessary, but it does make life a little easier.  Direnv automatically adjusts your environment variables based on your working directory.  This means that you can have different environment variables for each of your repos.  For more information, look [here.](http://direnv.net/)

Simply set each repo's local environment variables (in this case, that would be the driver_configs) in the .envrc file for your cookbook's directory.  An example .envrc file would look like:

```bash
export XEN_HOST='my_xenserver.my_company.local'
export XEN_REPO='my_xenserver_storage_repo'
export XEN_USER='my_xenserver_username'
export XEN_PASS='my_xenserver_password'

export KITCHEN_TEMP='my_test_kitchen_vm.template'
export KITCHEN_VM='my_test_kitchen_vm.name'
export KITCHEN_IP='my_test_kitchen_vm.ip'
export KITCHEN_HOSTNAME='my_test_kitchen_vm.ip_address/hostname'
export KITCHEN_USER='my_test_kitchen_vm.username'
export KITCHEN_PASS='my_test_kitchen_vm.password'
```

### ADJUST DRIVER_CONFIG IN .kitchen.yml TO PULL FROM ENV

Now that ENV contains all of our variables, adjust your driver_config section of your .kitchen.yml to look to ENV for the appropriate values.

```ruby
driver_config:
  xenserver_url: <%= ENV['XEN_HOST'] %>
  xenserver_username: <%= ENV['XEN_USER'] %>
  xenserver_password: <%= ENV['XEN_PASS'] %>
  storage_repo: <%= ENV['XEN_REPO'] %>
  server_template: <%= ENV['KITCHEN_TEMP'] %>
  server_name: <%= ENV['KITCHEN_VM'] %>
  ip_address: <%= ENV['KITCHEN_IP'] %>
  hostname: <%= ENV['KITCHEN_HOSTNAME'] %> #This value must be DNS resolvable, or be a valid IP address for your VM
  username: <%= ENV['KITCHEN_USER'] %>
  password: <%= ENV['KITCHEN_PASS'] %>
```

### ADJUST .gitignore TO ACCOUNT FOR .envrc

Add .envrc to your .gitignore file.  This way, you can keep your code base without ever checking in your sensitive data.
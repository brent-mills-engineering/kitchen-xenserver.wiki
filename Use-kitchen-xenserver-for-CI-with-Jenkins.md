### 1: Modify your Gemfile:

In your cookbook, modify your Gemfile to contain both `kitchen-vagrant` and `kitchen-xenserver`.

```ruby
source 'https://rubygems.org'

#gem 'berkshelf'
gem 'rake', '~> 10.1'
gem 'net-ssh', '>=2.6.5'

group :development do
  gem 'berkshelf', :git => "https://github.com/berkshelf/berkshelf.git"
  gem 'vagrant', :git => "https://github.com/mitchellh/vagrant.git", tag: "v1.5.2"
  gem 'test-kitchen'
  gem 'kitchen-vagrant'
  gem 'kitchen-xenserver'
  gem 'guard'
  gem 'guard-kitchen'
  gem 'foodcritic'
end

 group :plugins do
   gem 'vagrant-berkshelf', :git => "https://github.com/berkshelf/vagrant-berkshelf.git"
   gem 'vagrant-omnibus', :git => "https://github.com/schisamo/vagrant-omnibus.git"
 end
```

### 2: Replicate Your .kitchen.yml File:

**NOTE**

*I have been asked why I don't just use .kitchen.local.yml.  Using .kitchen.local.yml, then adding the file to .gitignore will definitely work.  It is an accepted practice and doesn't require using a script to flip the files.  However, using a .kitchen.#{driver}.yml file for each driver you support has a few advantages in my mind.  First, it allows all developers to quickly see how their code will be deployed on various systems.  It allows ops to deploy / test their code on multiple platforms from a single location.  Finally, it ensures I have a checked in copy of each .kitchen.yml variant, just to be safe.*

I went through a few iterations before arriving at this approach.  This allows users to run tests using Vagrant, but allows you to easily and reliably switch everything for Xenserver once checked into Git and handed to Jenkins.

Create a .kitchen.yml file that is configured for Vagrant.  Duplicate this file and name it .kitchen.vagrant.yml.  Then, create another copy, but customize it for Xenserver.  Name this copy .kitchen.xenserver.xml.

**.kitchen.yml**
```yaml
driver:
  name: vagrant

provisioner:
  name: chef_solo

platforms:
  - name: centos-6.6
    driver:
      provider: virtualbox

suites:
  - name: default
    run_list:
      - recipe[cookbook_name::recipe_name]
    attributes: { foo: "bar" }
    authorization:
      sudo:
        groups:
          - "qa_users"
          - "eng_users"
          - "ops_users"
        users:
          - "vagrant"
        passwordless: true
    busser:
      sudo: true
```

**.kitchen.vagrant.yml**
```yaml
driver:
  name: vagrant

provisioner:
  name: chef_solo

platforms:
  - name: centos-6.6
    driver:
      provider: virtualbox

suites:
  - name: default
    run_list:
      - recipe[cookbook_name::recipe_name]
    attributes: { foo: "bar" }
    authorization:
      sudo:
        groups:
          - "qa_users"
          - "eng_users"
          - "ops_users"
        users:
          - "vagrant"
        passwordless: true
    busser:
      sudo: true
```

**.kitchen.xenserver.yml**
```yaml
driver:
  name: xenserver

provisioner:
  name: chef_solo

platforms:
  - name: centos-6.6

suites:
  - name: default
    run_list:
      - recipe[cookbook_name::recipe_name]
    attributes: { foo: "bar" }
    authorization:
      sudo:
        groups:
          - "qa_users"
          - "eng_users"
          - "ops_users"
        users:
          - "kitchenci"
        passwordless: true
    busser:
      sudo: true
```

This gives you the ability to quickly dump either the .kitchen.xenserver.yml or .kitchen.vagrant.yml into the .kitchen.yml depending upon your needs.

### 3: Replicate Your chef.json Files:

Your chef.json file should likely be replicated if it will differ in any way.  Look for usernames, hostnames, and repositories.  If these are all the same between Vagrant and Xenserver in your environment, you can skip this step.

### 4: Install kitchen-xenserver on your Jenkins server.

```bash
sudo chef gem install --local ./kitchen-xenserver-0.1.2.gem
```

You will first need to install the uuidtools, fog, and fog-xenserver gems if you have not already done so.

### 5: Install the jenkins_prep.sh script on your Jenkins server.

I haven't checked this script into source control yet as I haven't decided where it should live.  

This script accepts a Jenkins Job name and either "vagrant" or "xenserver".  Using the files we prepped earlier, it switches your cookbook to work with either xenserver or vagrant on command.

[You can find a copy here.](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Jenkins-Prep-Script)

Install this script somewhere accessible to Jenkins and make chown it for the Jenkins user.

### 6: Configure your Jenkins Job.

In your Jenkins job, go to "configure" >> Build >> Execute Shell.  Enter the following:

```bash
/var/lib/jenkins/kitchen_prep.sh my-cookbook xenserver
kitchen verify
kitchen destroy
/var/lib/jenkins/kitchen_prep.sh my-cookbook vagrant
```

When Jenkins runs, it will adjust the workspace so that Test Kitchen will use Xenserver.  It will then run `kitchen verify` and `kitchen destroy`.  Finally, it will revert the workspace to Vagrant.

### 7: Configure Jenkins to use Repo-Specific Environment Variables

If you have set your .kitchen.yml to pull driver_config values from ENV, you can use a Jenkins plugin called "EnvInject Plugin" to pass the correct variables into each Jenkins Job.

Once you have installed EnvInject on your Jenkins server, you can edit the config for each Jenkins Job and click on "Configure".  Go to the "Build Environment" section and choose to "inject environment variables into the build process".  Point the "Properties File Path" to a .properties file for your Jenkins Job.  An example might point to: `/var/lib/jenkins/jobs/Cookbook-Job/.properties`.  The .properties file might look like:

```java
XEN_HOST = 'my_xen_host.mycompany.local'
XEN_SR = 'my_xen_storage_repo'
XEN_USER = 'root'
XEN_PASS = 'my_xenserver_password'

KITCHEN_TEMPLATE = 'my_kitchen_vm.template'
KITCHEN_VM = 'my_test_kitchen_vm'
KITCHEN_IP = 'my_test_kitchen_vm.ip'
KITCHEN_NAME = 'my_test_kitchen_vm.dns_name / ip'
KITCHEN_USER = 'my_test_kitchen_vm.user'
KITCHEN_PASS = 'my_test_kitchen_vm.pass'
```
Often, the initial Chef run during `kitchen converge` will alter or lock out the kitchenci user, thus breaking `kitchen verify`.  The following workaround will resolve this issue.

### Test Kitchen VM Template Configuration ###

When building your test-kitchen VM template, create a "kitchenci" user and grant said user full passwordless sudo access to the template system:

```bash
useradd kitchenci
echo 1mapa55w0rd | passwd kitchenci --stdin
echo '#Allow kitchenci user to run any command without a password for Kitchen tests.' >> /etc/sudoers
echo 'kitchenci ALL=(ALL)       NOPASSWD: ALL' >> /etc/sudoers
```

This gives you a user account aside from root that you can use for the entire test-kitchen workflow.

### Chef-Cleanup Recipe ###

A "chef-cleanup" recipe is a common way to remove artifacts after your initial Chef run.  It can also be used to ensure continued access for our "kitchenci" user before the initial ssh tunnel is closed and we get locked back out of our test VM.

```bash
#
# Cookbook Name:: myfirstcookbook
# Recipe::  chef-cleanup
#
# Copyright 2015, MyCompany
#

# Lock the chefaccount user that Chef uses to modify configs.
execute "lock-chefuser-account" do
        command "passwd -l chefaccount"
        only_if 'grep chefaccount /etc/passwd'
end

# Ensure that the kitchenci user retains root level access to the test VM.
execute "ensure-kitchenci-access" do
        command "echo \'#Allow kitchenci user to run any command without a password for Kitchen tests.\' >> /etc/sudoers"
        command "echo \'kitchenci ALL=(ALL)       NOPASSWD: ALL\' >> /etc/sudoers"
        only_if 'grep kitchenci /etc/passwd'
end

```

This approach has a few benefits.  First, this will only alter /etc/sudoers if a user named "kitchenci" already exists on the system.  By naming our test kitchen user "kitchenci", we have created a user that will only ever exist on our Test Kitchen VM Template and the VMs spawned during kitchen runs.  Thus you can check this into git without fear of it leaving a hole in your security.  Second, we don't have to modify any other recipes / cookbooks used by our cookbook.  Regardless of what is changed, we can ensure that we have retained access (If you lock down SSH as part of your Chef run, you can use this same approach to open it back up for the kitchenci user).

### kitchen-xenserver Gem Configuration ###

When you set up your kitchen-xenserver gem, adjust the :username and :password variables to match "kitchenci" and "1mapa55w0rd", or whatever username and password you have chosen for your kitchenci user.
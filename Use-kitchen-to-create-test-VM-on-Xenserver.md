** Before you get started **

Look at your .kitchen.yml file and find the "suites" section.  If you have more than one suite in your "suites" section, you should review each and determine which you would like to use.  You can specify by the "- name: " attribute.

##CREATING A TEST-KITCHEN VM ON XENSERVER

The "converge" command is used to stand up a new Test-Kitchen VM and run your cookbooks against it.  By default, one VM will be stood up for every suite in your .kitchen.yml file.

```bash
kitchen converge
```

If you want to specify a suite name, you would run:

```bash
kitchen converge #{suite.name}
```

##VERIFYING A TEST-KITCHEN VM ON XENSERVER

The "verify" command is used to run your serverspec, bats, etc. tests against your new Test-Kitchen VM.  If your VM is already running, "verify" will run immediately.  If your VM is not running, "converge" will be run, followed by "verify".  As with "converge", the default behavior of "verify" is to stand up and test one VM per suite in your .kitchen.yml file.

```bash
kitchen verify
```

If you want to verify only a specific suite, you would run:

```bash
kitchen verify #{suite.name}
```

##DESTROYING A TEST-KITCHEN VM ON XENSERVER

The "destroy" command is used to destroy created Test-Kitchen VMs on Xenserver.  By default, this command will destroy all Test-Kitchen VMs listed in your .kitchen.yml file.

```bash
kitchen destroy
```

If you want to destroy only a specific VM, you can specify it by its suite name.  To do this, you would run:

```bash
kitchen destroy #{suite.name}
```
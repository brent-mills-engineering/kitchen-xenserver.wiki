I recently ran into an issue where Jenkins would attempt to run `kitchen verify`, but would fail with an SSH error since the VM would never be created.

The reason for this was that, during my setup and experimentation, I had accidentally orphaned an instance of my kitchen VM.  To resolve the issue, I had to do the following:

### 1:  Log into your Jenkins server over SSH and go to the relevant job's workspace:

```bash
ssh user@jenkins.mycompany.local
cd /var/lib/jenkins/jobs/my_job/workspace
```

### 2:  Run a `kitchen list`.  The results should tell you that the last action was a converge.

```bash
Instance               Driver     Provisioner    Last Action
default-os-platform    Xenserver  ChefSolo       Converged
```

### 3:  Delete the .yml files from inside your .kitchen directory.

```bash
rm .kitchen/*.yml
```

These files only exist when a Kitchen VM exists.  By removing them, you remove the state of any orphaned instances.  Make sure to also clear these VMs from your XenServer if they still exist.
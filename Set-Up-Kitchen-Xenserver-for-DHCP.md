Unfortunately, there isn't an easy way to pull a VM's IP address from XenServer using Fog.  There is, however, a way to pull a MAC address.  To get around this issue, I used the following workaround:

##On Your DHCP Server:##
* Create a file called leases.record.
* Use public key auth to allow passwordless scp from your DHCP server to your Jenkins server (or whatever system you need to access).
* Create a series of cron jobs that check /var/lib/dhcp/dhcpd.leases against leases.record every 10 seconds.  If they don't match, overwrite leases_record with /var/lib/dhcp/dhcpd.leases and scp a copy of leases.record to your user on your Jenkins server (I recommend using a service account called dhcp_user so that you can appropriately lock down their permissions).

##On Your Jenkins (or other CI tool) Server:##
* Add the Jenkins user to the dhcp_user's group.  Ensure the group has read permissions on dhcp_user's home directory.
* Create a link from the Jenkins user's home directory (usually /var/lib/jenkins/) to the dhcp_user's home directory (should be /home/dhcp_user). *I named this link dhcp_spyglass.  Kitchen-Xenserver looks for this directory at /var/lib/jenkins/dhcp_spyglass*.

##Functionality:##
Now, every time a new system spins up with a DHCP address, it gets an entry in the dhcp.leases file.  Once the next cron job runs, the difference will be picked up, propagated to leases.record, and then sent to your Jenkins system's dhcp_user.  The kitchen-xenserver driver will pull the MAC address from the new VM and search /var/lib/jenkins/dhcp_spyglass/leases.record for an associated IP address.  Upon finding a match, it will assign said IP to your machine for use in converge, verify, destroy, etc.

##NOTES:##
If you wish to change where kitchen-xenserver looks for DHCP leases, edit line 166 of kitchen-xenserver/lib/kitchen/driver/xenserver.rb.  
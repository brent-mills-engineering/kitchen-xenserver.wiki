## 1. Clone the kitchen-xenserver repo to your system.

For the purposes of this example, I am using a repositories directory (called ~/repos/ ) in my home directory.
```bash
cd ~/repos
git clone https://github.com/kaizoku0506/kitchen-xenserver.git
cd kitchen-xenserver
```

## 2. Modify the xenserver.rb file to match your environment.

The following configs will need to be set in the kitchen-xenserver/lib/kitchen/driver/xenserver.rb file before compiling the gem.

VM CONFIGS

| VARIABLE            | DESCRIPTION                                       |
| ------------------- | ------------------------------------------------- |
| :server_name        | Desired VM name for VMs created by Test Kitchen.  |
| :server_template    | Template from which VMs will be cloned.           |

VM SSH CONFIGS

| VARIABLE            | DESCRIPTION                                              |
| ------------------- | -------------------------------------------------------- |
| :username           | SSH username for created VMs.                            |
| :password           | SSH password for created VMs.                            |
| :ip_address         | Static IP address for created VMs.                       |
| :hostname           | DNS resolvable hostname (or IP address) for created VMs. |
| :port               | SSH port for created VMs.                                |
| :ssh_timeout        | SSH timeout for created VMs.                             |
| :ssh_retries        | SSH retries for created VMs.                             |

XENSERVER CONFIGS

| VARIABLE            | DESCRIPTION                                       |
| ------------------- | ------------------------------------------------- |
| :storage_repo       | Desired storage repo to be used for created VMs.  |

CONNECTION CONFIGS (Set inside the self.connection method.)

| VARIABLE            | DESCRIPTION                                       |
| ------------------- | ------------------------------------------------- |
| :provider           | Xenserver.                                        |
| :xenserver_url      | Xenserver IP Address.                             |
| :xenserver_username | Xenserver Username.                               |
| :xenserver_password | Xenserver Password.                               |

## 3. Compile the gem.
```bash
gem build ./kitchen-xenserver.gemspec
```

## 4. Install the gem.
```bash
sudo chef gem install --local ./kitchen-xenserver-1.0.1.gem
```
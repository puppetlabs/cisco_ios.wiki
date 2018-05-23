**# Please note that these instructions will change with the module.**

# Install and configure the cisco_ios module
## Install from source 
> Note: These steps will be simplified after the next netdev_stdlib release.

1. Download and extract the [git zip archive](https://github.com/puppetlabs/cisco_ios/archive/master.zip) of this `cisco_ios` module into the `/etc/puppetlabs/code/modules/cisco_ios` directory
2. Install the `resource_api` helper module:
```
puppet module install puppetlabs-resource_api
```
3. Download the `resource_api` branch of the `netdev_stdlib` repo, and copy it into the `cisco_ios/lib` directory:

```
git clone https://github.com/tphoney/netdev_stdlib.git -b resource_api
cp -r netdev_stdlib/lib/puppet* /etc/puppetlabs/code/modules/cisco_ios/lib/
```
4. Find the location for device.conf: 
```
puppet config print deviceconfig
```
5. Create / edit an entry for the device (in this example, named `cisco_device.puppetlabs.net`) in `device.conf`:
```
[cisco_device.puppetlabs.net]
type cisco_ios
url file:///etc/puppetlabs/puppet/cisco_device.puppetlabs.net.yaml
```
6. Create the credentials file (`/etc/puppetlabs/puppet/cisco_device.puppetlabs.net.yaml`) for the device:
```
"address": "cisco_device.puppetlabs.net"
"port": 22
"username": "admin"
"password": "<PASSWORD>"
"enable_password": "<PASSWORD>"
```
7. Include the `cisco_ios` and `resource_api::server` classes in a simple manifest.pp:
```
include cisco_ios
include resource_api::server
```
8. Apply the manifest to install the module:
```
puppet apply manifest.pp
```
## Set up the Puppet master
1. Install the [`puppetlabs-resource_api`](https://forge.puppet.com/puppetlabs/resource_api) module.
2. Classify your Puppet master with the `resource_api::server` class.
3. Run the agent on the master to apply the changes.

# Get and set resources

The list of resources that are currently implemented are in the [cisco_ios README](https://github.com/puppetlabs/cisco_ios/blob/master/README.md).

Run the following command to get resources:
```
puppet device --resource --target cisco_device.puppetlabs.net ntp_config
```
Run the following command to set resources: 
```
puppet device --verbose --target cisco_device.puppetlabs.net --apply manifest.pp 
```
Useful flags:
```
--debug
# display additional logging during the puppet operation. With the cisco_ios module it will show the CLI commands being sent to the cisco box.
 
--trace
# display the ruby stack trace if the puppet operation fails
```

# Dependencies
* Ensure you install the ruby-dev gem.
* On Ubuntu install a libffi-dev and rake.

# Issues
Please raise any issues in the [GitHub repo](https://github.com/puppetlabs/cisco_ios/issues).

# Feedback
This module is under active development. Feedback on the following questions would be appreciated.

* What version of the Puppet agent are you running?
* What version of PE are you running?
* Were you able to connect to a box and return resource information?
* What were the devices and versions of cisco boxes you ran against?
* What was the output of the puppet resource command with debug on?
* How was the installation process - were any instructions missing or unclear?
* What have you found confusing when using this module?
* Our credentials are stored in a flat file - what are your guidelines for storing and specifying credentials? Are there standards that you have to follow?
* Puppet device (if applicable): What is missing - documentation, functionality, support? 
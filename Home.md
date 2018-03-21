**# Please note these instructions will change as the module.**

# How to install and configure the module. 
## Simple setup (puppet resource only)

Follow the steps 1 through 5 only. If you want to run just the puppet resource command, this allows you to interrogate the device. The module can be installed on machine that has the puppet agent.

## Advanced setup (puppet resource and puppet device)

It allows interrogation of the device and changing the configuration. Install the module on to the puppet master, making sure the puppet master has network access to the target cisco device. 

Other deployments are not supported as yet. eg having the master and device on separate machines.

## Installing from source. 

1. You should have access to the Github repo. 
1. Download extract the git tar into a directory (/etc/puppetlabs/code/modules) eugh, this sucks
1. Find the location for device.conf 
```
puppet config print deviceconfig
```
Create / edit an entry for the cisco ios device, one entry per device
```
[target]
  type cisco_ios
  url file:///Users/tp/.puppetlabs/etc/puppet/cisco.conf
```
1. Create the credentials hocon file eg  /Users/tp/.puppetlabs/etc/puppet/cisco.conf
```
default: {
  node: {
    "address": "cisco_device.puppetlabs.net"
    "port": 22
    "username": "admin"
    "password": "<PASSWORD>"
    "enable_password": "<PASSWORD>"
  }
}
```
1. install the net-ssh-telnet and puppet-resource_api gems for the agent as root
```
/opt/puppetlabs/puppet/bin/gem install net-ssh-telnet
/opt/puppetlabs/puppet/bin/gem install puppet-resource_api
/opt/puppetlabs/puppet/bin/gem install pry
```
1. **The following steps are only required if running puppet device command**
1. Install java (puppet server uses ruby running on a jvm) eg on RHEL
```
yum install java
```
1. install the puppet-resource_api gem on the pupet server 
```
/opt/puppetlabs/bin/puppetserver gem install puppet-resource_api --no-ri --no-rdoc
```
1. restart puppet server 
```
systemctl restart pe-puppetserver.service
```

# How to get resources
Here is a list of resources currently implemented https://github.com/puppetlabs/cisco_ios/tree/master/lib/puppet/type

network_interface
ntp_auth_key
ntp_config
ntp_server
snmp_community
snmp_notification_recieiver
syslog_server
tacacs
The command 
```
env FACTER_url="file:///Users/tp/.puppetlabs/etc/puppet/cisco.yaml" puppet resource ntp_config
```
## Useful additional flags
```
--debug
# display additional logging during the puppet operation. With the cisco_ios module it will show the CLI commands being sent to the cisco box.
 
--trace
# display the ruby stack trace if the puppet operation fails
```
# Goals
We are still early in development. It would be of great help if you could install the module and run the puppet resource command against the supported resources. We're happy to assist with this effort. The following feedback would be appreciated.

## Useful information for us:
* What version of puppet agent are you running ?
* What version of PE are you running ?
* Could you get it to connect to a box and return some resource information?
* What are the devices and versions of cisco boxes you ran against ?
* The output of the puppet resource command with debug on.

## What would prevent you from using this today 
* Was installation ok - were any instructions missing or unclear ?
* What was confusing ?
* Our credentials are stored in a flat file, what are your guidelines for storing and specifying credentials - is there a standard that you are bound by ?
* If applicable: Puppet device: what is missing, documentation ? functionality ? support ? 

# Extended goals
## Running puppet device
* Running the new version of puppet device, that gives apply like functionality
* Running the new version of puppet device, that gives resource like functionality
* Running the new version of puppet device, that gives remote facts

# Issues and Dependencies
When first getting this set up and running on test machines we encountered some issues, as below. If you hit issues check these points

* Dependencies: ensure ruby-dev gem is installed.
* On Ubuntu we found that we needed: libffi-dev and rake to be installed.
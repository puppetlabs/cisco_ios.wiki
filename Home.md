**# Please note these instructions will change with the module.**

# How to install and configure the module. Installing from source
## Puppet agent setup (puppet resource commands only)

Follow the steps for installing on an agent. If you want to run just the puppet resource command, this allows you to interrogate the device. The module can be installed on machine that has the puppet agent.

## Setting up the puppet master (puppet resource and puppet device commands)

It allows interrogation of the device and changing the configuration. Install the module on to the puppet master, making sure the puppet master has network access to the target cisco device. 

## Installing from source (agent setup) 

* You should have access to the Github repo
* Download extract the git tar into a directory (/etc/puppetlabs/code/modules) eugh, this sucks
* Find the location for device.conf 
```
puppet config print deviceconfig
```
* Create / edit an entry for the cisco ios device, one entry per device
```
[target]
  type cisco_ios
  url file:///Users/tp/.puppetlabs/etc/puppet/cisco.conf
```
* Create the credentials hocon file eg  /Users/tp/.puppetlabs/etc/puppet/cisco.conf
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
* Include the cisco_ios class eg in a simple manifest.pp
```
include cisco_ios
```
* Run an apply to install
```
puppet apply manifest.pp
```
## Setting up the puppet master
* Install the [`puppetlabs-resource_api`](https://forge.puppet.com/puppetlabs/resource_api) module
* Classify your puppet master with the resource_api::server class
* Run the agent once on the master to apply the changes

# How to get resources
Here is a list of resources currently implemented https://github.com/puppetlabs/cisco_ios/tree/master/lib/puppet/type
Some examples:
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
* Running the new version of puppet device, that gives apply like functionality **COMPLETE**
* Running the new version of puppet device, that gives resource like functionality **COMPLETE**
* Running the new version of puppet device, that gives remote facts

# Issues and Dependencies
When first getting this set up and running on test machines we encountered some issues, as below. If you hit issues check these points

## Dependencies
* ensure ruby-dev gem is installed.
* On Ubuntu we found that we needed: libffi-dev and rake to be installed.

## Issues
* https://tickets.puppetlabs.com/browse/PUP-2368 Boolean attributes do not work if they are the only attribute that changes.  This fundamentally breaks the tacacs resource.
* [bug to be created] network_interface is not ensurable. This means we cannot delete / add interfaces.
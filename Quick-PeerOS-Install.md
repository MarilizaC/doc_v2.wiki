## Quick PeerOS Install
The quick install method uses Vagrant with VirtualBox and other supported hypervisors. Choose the hypervisor of your choice or based on your system requirements. Be sure that your system can accommodate the default settings assigned to a peer, including the following:

* RAM size: 4098 MB
* Disk storage size: 50 GB
* CPU quantity: 2 (cores)

After creating a peer, you can modify the peer settings manually or by using one of the Subutai software components. For details about the software components [link here...]().

### Basic setup using Vagrant with VirtualBox
The easiest and quickest way to get a Subutai Peer running on any platform is to use Vagrant with VirtualBox. This guide shows you how to set up Vagrant and create a peer based on Debian 9.x.

**_Prerequisites_**   
Download the latest Vagrant 2.0.1 and VirtualBox 5.1.0 or higher from their respective websites.    
:pencil: **``Note``** | Don't use package managers to install these software: package manager versions are usually out of date. 

With the prerequisite software installed, you can proceed to the steps below:

1. Create the Vagrantfile (minimal) with the subutai/stretch box (Debian-based)   
`$ vagrant init --minimal subutai/stretch`

2. Install the subutai and vbguest vagrant plugins   
`$ vagrant plugin install vagrant-subutai`   
`$ vagrant plugin install vagrant-vbguest`   

3. Create and start running the Subutai peer   
`$ vagrant up`

During processing, when asked for the bridge interface you want to use, the first option provided by Vagrant is usually the right one. This is the network interface that is actively used to connect to the Internet.

**_Congratulations! You have a peer!_**   
At the end of the output, you should see a message similar to the following:

```
default:
default: SUCCESS: Your peer is up. Welcome to the Horde!
default: ----------------------------------------------
default:
default: Next steps ...
default: Make sure Subutai's E2E Extension/Plugin is installed in your browser
default: Search for 'Subutai' in your browser's extension/plugin store to find 
it and install.
default:
default: Console URL: https://172.16.1.121:8443
default: Default u/p: 'admin' / 'secret'
default:
default: Vagrant ssh and change the default 'subutai'/'ubuntai' user password!
default: If you forget the url, just take a look in .vagrant/generated.yml
``` 

After your Peer has been created, you can to log into its Management Console to perform updates and maintenance tasks. To access the Console: 

* From the output above, you can see the IP based URL (IP address and port number) of the Console, which you can enter on a browser's address bar:   
`Console URL: https://172.16.1.121:8443`

* Below the URL are the login credentials:   
`Default u/p: 'admin' / 'secret'`


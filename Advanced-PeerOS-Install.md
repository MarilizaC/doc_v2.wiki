## Advanced PeerOS Install

Users can manually install PeerOS through the Advanced Install option, which allows flexibility in that you can specify the configurations to be included in the setup. This guide describes the recommended way of installing Subutai PeerOS on a fresh Debian system. Alternatively, the [Quick Install]() option is also available, which uses the default setup and settings. 

Subutai, which is based on Debian, has its own Debian repository. Setting up the Debian system involves the following procedures:
* Installing Subutai to convert the host into a Subutai Resource Host (RH)
* Importing a special container named “management”, which automatically installs the Subutai Management Console in the RH, to convert it into a Subutai Peer

#### Before you start
:heavy_exclamation_mark: Don’t forget to set aside extra disk, partition, or volume.

* Extra disk, partition, or volume    
Whether you plan to install Subutai in a virtual machine or a fresh server, it is mandatory to have a separate disk, partition, or logical volume. It will serve as storage for your resource host. Refer to the hardware requirements and the rest of this section before initiating your installation.
* Using your email or social networking accounts     
Your email or social network account details are used only for verification and for setting up your unique username identifier. You may receive occasional product and community updates, but rest assured that your details will neither be used to send spam mails nor to solicit network contacts. Such practices are totally against our policies.
   
#### Hardware requirements
Unlimited hardware configuration options are possible. However, when setting up a peer with a single resource host, we recommend running it on a virtual machine with the following minimum requirements:

* 2 or more CPU cores
* 4 GB of RAM (8 GB or more is best)
* 2 disks or partitions - one for the operating system (more than 10 GB), and one for container storage (more than 100 GB)
* 1 network adapter - preferably 1 Gbit (bridged)

When running Subutai on a virtual machine, take note of the following guidelines with regard to hardware:
  * Peers can run on Hyper-V, GCE, AWS, KVM, VirtualBox, VMware, and Parallels. Make sure that these virtual hardware resources are available to the guest operating system.
  * A virtual machine is not necessary, but will prove a convenient approach. Peers can be installed on an existing physical host with full security and isolation without a VM. In this case, similar hardware requirements apply to the existing physical host.

#### Operating system requirements
Review these general caveats and requirements for the operating system on which you want to install Subutai:
* Using a freshly installed Debian stable operating system is preferable.
* Update all system components to the latest available version including system libraries and the kernel.
* Avoid installing additional components on the system.
* Avoid desktop distributions due to NetworkManager’s dnsmasq running on port 53.    
  :heavy_exclamation_mark: If not possible, be sure to disable dnsmasq on desktop editions.
* Ensure that the system has network connectivity (via a bridge if virtual), either with a static IP or one provided by DHCP.
* Before installing Subutai, verify that the required network ports listed below are not used:
  * udp/53 - DNS service port
  * udp/67 - DHCP service port
  * tcp/80 - Web service port
  * tcp/443 - Secure web service port
  * udp/1900 - Service discovery service port
  * udp/6881 - P2P service port
  * tcp/8086 - Metrics service port
  * tcp/8443 - Subutai Management Console web service port
  * tcp/8444 - Subutai Management LAN communication service port
  To verify, run `sudo lsof -i :53`, for example.
* After your installation, set the file descriptor limit by adding it to the `/etc/profile` file:   
  `echo “ulimit -n 65535”`
* Make sure to restart your computer after you have completed the installation and set up procedures.
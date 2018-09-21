### Maintaining your Vagrant plugins
Here are best practice guidelines when using the Vagrant providers and boxes:

* Always make sure that your Vagrant boxes and plugins are up to date.
  * How to update Vagrant boxes
  * How to update the Vagrant Subutai plugin
* If you have more than two hypervisors in your system, make sure to turn on and use only one at a time; otherwise, they will collide when used in parallel.
* Before running updates and configuration tasks on Hyper-V, be sure that you have the required Administrator privileges.
* See the Common Errors section with details on troubleshooting procedures and guidelines.

#### How to update Vagrant boxes
When updating Vagrant boxes, make sure that you specify the provider in the command. Use the following command for the appropriate provider:

|Vagrant provider|Update command|
|----------------|--------------|
|VirtualBox|vagrant box update --box subutai/stretch --provider virtualbox|
|Hyper-V|vagrant box update --box subutai/stretch --provider hyperv|
|Libvirt|vagrant box update --box subutai/stretch --provider libvirt|
|VMware Workstation or Fusion|vagrant box update --box subutai/stretch --provider vmware_desktop|
|Parallels|vagrant box update --box subutai/stretch --provider parallels|

#### How to update the Vagrant Subutai plugin
`vagrant plugin update vagrant-subutai `

#### Common errors encountered when using Vagrant plugins
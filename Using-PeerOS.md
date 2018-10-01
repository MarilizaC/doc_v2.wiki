## Using PeerOS

This section contains the instructions for installing and setting up Subutai PeerOS. As beginners or advanced users, you can learn how to create and run your own peers.

#### [The Subutai PeerOS: An Overview](#The-Subutai-PeerOS)

#### [Get to Know the PeerOS Components](https://github.com/MarilizaC/doc_v2/wiki/Get-to-Know-the-PeerOS-Components)

#### [Quick PeerOS Install](https://github.com/MarilizaC/doc_v2/wiki/Quick-PeerOS-Install)
* [Basic setup using Vagrant with VirtualBox](https://github.com/MarilizaC/doc_v2/wiki/Basic-setup-using-Vagrant-with-VirtualBox)
* [Basic setup using Vagrant with other supported hypervisors](https://github.com/MarilizaC/doc_v2/wiki/Basic-setup-using-Vagrant-with-other-supported-hypervisors) 

#### [Advanced PeerOS Install](https://github.com/MarilizaC/doc_v2/wiki/Advanced-PeerOS-Install)

#### Manage Peers
* Access and manage peers through the Subutai Console
* Manage peers using the Subutai Control Center
* Register peers with Bazaar
* Update resource host and other components

***

### <a name="The-Subutai-PeerOS"> </a> The Subutai PeerOS: An Overview

#### What is it?

<img align="left" src="https://github.com/MarilizaC/icons/blob/master/icon_peerOS.png" /> PeerOS is a multiplatform software bundle that serves as the building block of Subutai’s peer-to-peer (P2P) cloud services. As a free and open source software, it is available to anyone who wants to run peers, within a virtual environment in the cloud, that can be shared or rented out to other users. 

#### How it works
The first thing to do is install PeerOS on each of your bare metal Debian servers or resource hosts. Then, you need to install the Management Software and Console on one of them, to serve as the management host. The Management Console, allows you to manage your distributed, containerized cloud environments. Through the Console, you can register more servers and create container clouds, also called environments. Containers within an environment are connected to one another via an overlay P2P network. Our Control Center application provides you with an easy SSH access to the internals of your environment. Moreover, you can peer your Subutai instance with a remote one, enabling you to use its resources or share your resources with it. Finally, if you want to, you can sell or rent your resources, or pay to use someone else’s resources via Subutai Bazaar, our central site or marketplace.

To learn more, see [Subutai PeerOS](https://subutai.io/peer-os.html).

#### Get started with PeerOS

<table>
 <tr rowspan="2" align="center"> 
  <td> 🔻 <br>
   <a href="https://github.com/MarilizaC/doc_v2/wiki/Quick-PeerOS-Install"> Quick Install </a>    
  </td>
  <td> 🔻 <br>
   <a href="https://github.com/MarilizaC/doc_v2/wiki/Advanced-PeerOS-Install"> Advanced Install </a>
  </td>
 </tr>
</table>
   





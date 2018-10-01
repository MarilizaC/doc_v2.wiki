### Get to Know the PeerOS Components

Here are the integrated components behind the Subutai PeerOS:

<table>
 <tr>
   <td> Debian package
   </td>
   <td> Used to install PeerOS into resource hosts.
   </td>
 </tr>
 <tr>
   <td> LXC (Linux Containers)
   </td>
   <td> We use <a href="https://linuxcontainers.org/lxc/introduction/"> Linux containers </a> as basic building blocks for Subutai environments. 
   </td>
 </tr>
 <tr>
   <td> P2P Daemon
   </td>
   <td> For intra-environment connectivity between containers, we use our homegrown <a href="https://github.com/subutai-io/p2p"> P2P Cloud </a>.
   </td>
 </tr>
 <tr>
   <td> Subutai Agent
   </td>
   <td> We use <a href="https://github.com/subutai-io/agent"> Subutai Agent </a> on each resource host to expose its resources to the Console and Bazaar.
   </td>
 </tr>
 <tr>
   <td> Management Console
   </td>
   <td> The <a href=""> Subutai Management Console (link -- How to use Subutai Console) </a> of the Management Software is an application that exposes peer functionality and allows it to be registered with Bazaar.
   </td>
 </tr>
</table>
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
   <td> We use Linux containers as basic building blocks for Subutai environments.
   </td>
 </tr>
 <tr>
   <td> P2P Daemon
   </td>
   <td> We use [Linux containers](https://linuxcontainers.org/lxc/introduction/) as basic building blocks for Subutai environments.
   </td>
 </tr>
 <tr>
   <td> P2P Daemon
   </td>
   <td> For intra-environment connectivity between containers, we use our homegrown [P2P Cloud](https://github.com/subutai-io/p2p).
   </td>
 </tr>
 <tr>
   <td> Subutai Agent
   </td>
   <td> We use [Subutai Agent](https://github.com/subutai-io/agent) on each resource host to expose its resources to the Console and Bazaar.
   </td>
 </tr>
 <tr>
   <td> Management Console
   </td>
   <td> The [Subutai Management Console] (link -- How to use Subutai Console) application exposes peer functionality and allows it to be registered with Bazaar.
   </td>
 </tr>
</table>
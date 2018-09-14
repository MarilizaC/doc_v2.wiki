## FAQs
Here are answers to frequently asked questions about Subutai, the open source project and the platform.

### General Questions

##### _What is Subutai PeerOS?_
Subutai is a next generation peer-to-peer (P2P) cloud computing and Internet of Things platform. Subutai peers collaborate and share resources to create secure virtual environments, tying together the shared network and machine resources across peers. Subutai’s cloud software stack is mature (v7.0), easy-to-deploy, proven, and can be immediately applied across countless application areas, both commercially and privately.

To learn more, see [Subutai PeerOS](https://subutai.io/peer-os.html).

##### _Does Subutai have anything to do with cloud storage such as iCloud or Google Cloud?_
Short answer: No, for iCloud. Kind of, for Google Cloud.

Google Cloud is not a cloud storage solution, rather it is much more than that as a full Infrastructure-as-a-Service (IaaS) cloud solution. Subutai is also an IaaS cloud solution that allows you to install an entire virtual data center using it with applications and their parts: i.e., a LAMP or RoR stack for example. The difference is that Google Cloud only lets you use their servers and infrastructure for hosting your applications. Your apps run on Google’s data centers and hardware, not your or your preferred peers in your preferred locations. Subutai gives you this and it can even run in Google’s Cloud, if that’s what you want.

iCloud is Apple’s wannabe cloud. It’s very close to a storage solution where you can store Apple application data. However, it has some applications running on it too. It is like a small SaaS on top of a cloud storage solution specifically for Apple’s macOS and iOS platforms.

##### _Is Subutai only for individual home users? Do you have an enterprise edition for businesses?_
Subutai leverages the power of peer economics to enable individual and business users to both buy and sell cloud services. There is no “enterprise” edition of Subutai: the products serve both individuals and businesses. It is easy enough for non-technical professionals, and feature-rich enough for IT professionals and commercial use.

##### _Can Subutai be used as part of a larger system such as OpenStack?_
Sure. Subutai runs on anything that has resources. OpenStack is a virtualization and IaaS cloud management solution used mostly for private clouds on premises. Subutai can run on the virtual machines that OpenStack manages.

##### _How does Subutai protect me from cyberattacks or viruses?_
Subutai offers several layers of isolation between your computer and containers it rents out to tenants who use your hardware. Your host machine is protected from the containers of your tenants. Those containers could be infected with malicious software, but they won’t have a chance to jump out of that sandbox. We do various other things to also make sure the root in a container never maps to a privileged user in the host running them.

We’re working on additional enhancements both in hardware and in software to improve security. 

* For one is the use of Trusted Platform Modules (TPM), and Hardware Security Modules (HSM) if available. The Subutai Blockchain Router, for example, has a TPM that it uses to secure boot the router to make sure no critical software running on it has been compromised.
* We’re doing research into a hardware Dynamic Information Flow Tracking system that introspects each operation the router’s CPU takes using debugging interfaces with other real time processors and the FPGA.
* We’re very proud to have implemented a hardware based variant of the Aho-Corasick pattern matching algorithm to use fuzzy hashing to locate viruses in streams coming in and going out of the router.

##### _How is Subutai different from Golem or SONM?_
There seems to be some similar blockchain projects, however, Subutai stands alone with regard to its function, architectural robustness, and ecosystem readiness.

Subutai stands out as an adaptive infrastructure cloud across peer resources using sophisticated algorithms for edge resource provisioning on containers to create a virtual cloud environment. These other solutions are not true cloud systems. Golem only deals with computation, chopping down a task into many smaller tasks to feed them to many systems for parallel computation, and then reassembling the results. Golem is like Amazon Lambda, while Subutai is like EC2. Golem only goes so far, only working on certain kinds of problems. It is not an IaaS cloud implementation like Subutai. Likewise, neither is SONM.

More importantly, unlike other products that are at the very early stages of product development, Subutai is a mature, functioning platform, and is already being deployed by a community of users.

##### _Can I use Subutai on its own? Do I need to use the Bazaar?_
Yes, you can use the Subutai PeerOS independently. Users are free to choose to utilize one, some, or all Subutai products. You do not need to join the Bazaar or use the Blockchain Router in order to benefit from the PeerOS features.

##### _Is GoodWill a blockchain based currency, or is it handed out by the Bazaar?_
GoodWill is the token currency used in the Subutai Bazaar. It is a lightweight digital asset token used in the exchange and purchase of peer resources and other services. It is not blockchain based, and cannot be exchanged for value outside the Subutai platform.

##### _What is KHAN?_
KHAN™ is an Ethereum blockchain-based reserve currency token that is the default and ubiquitous currency across the Subutai Platform. KHAN’s reserve currency used across ISPs is similar to USD across countries; as a utility token (vs. security token), KHAN can be reliably used without restriction worldwide, independently of the Subutai platform.

##### _Who is behind Subutai?_
Subutai is a product of OptDyn, Inc., a five year old company with a multinational, globally-distributed team. OptDyn leadership includes Open Source trailblazers:
* co-CEO Jon "maddog" Hall (early Linux evangelist, educator, advisor, Linux Pro Magazine columnist, and Board Chair for the Linux Professional Institute);
* Founder and co-CEO Alex Karasulu (original author of the Apache Directory Server, the foundation of IBM’s Rational Directory Server and Websphere Application Server; founder of Safehaus, whose Open Source low-resource mobile OTP algorithms have been adopted by Google Authenticator; developed software products that power solutions by Atlassian, Cisco, and Polycom); and
* Director of Marketing and Media Sally Khudairi (Apache Software Foundation VP Marketing & Publicity; former W3C Head of Communications; launched Creative Commons).

To better know our leaders and advisors, click [here](https://optdyn.com/about).
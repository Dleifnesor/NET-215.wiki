<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Network Protocols</h2>
<p class="whitespace-pre-wrap break-words">A network protocol defines rules and conventions for communication between network devices, including:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Mechanisms for devices to identify and make connections with each other</li>
<li class="whitespace-normal break-words" index="1">Formatting rules that specify how data is packaged into messages</li>
<li class="whitespace-normal break-words" index="2">Rules on how those data "packages" are sent and received</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Protocol Suites and Layering Models</h2>
<p class="whitespace-pre-wrap break-words">One universal protocol for all data transmission is inefficient because:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Transmission media can change (wired to wireless)</li>
<li class="whitespace-normal break-words" index="1">Addressing can change (IPv4 to IPv6)</li>
<li class="whitespace-normal break-words" index="2">Systems may run multiple instances of a service</li>
</ul>
<p class="whitespace-pre-wrap break-words">Network developers realized the need to develop modular protocols that focus on one aspect of communication at a time.</p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Network Layer Models</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">The fundamental abstraction used to collect protocols into a unified whole is known as a layering model</li>
<li class="whitespace-normal break-words" index="1">Layers help protocol designers and implementers manage complexity</li>
<li class="whitespace-normal break-words" index="2">Layering allows focus on one aspect of communication at a given time</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Benefits of Layering Models</h3>
<p class="whitespace-pre-wrap break-words">Using a layered model:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Assists in protocol design with defined information and interfaces</li>
<li class="whitespace-normal break-words" index="1">Fosters competition because products from different vendors can work together</li>
<li class="whitespace-normal break-words" index="2">Prevents technology changes in one layer from affecting other layers</li>
<li class="whitespace-normal break-words" index="3">Provides a common language to describe networking functions</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">OSI Model</h2>
<p class="whitespace-pre-wrap break-words">The OSI (Open Systems Interconnection) model uses encapsulation, which is the process of prepending and appending to the data being sent. Each layer encapsulates the data in its own headers, which that protocol then removes when the data reaches its destination.</p>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Ethernet Frame Format</h2>
<p class="whitespace-pre-wrap break-words">The term frame format refers to the way a packet is organized, including details such as the size and meaning of individual fields.</p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">MAC Addresses in Ethernet Header</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">MAC addresses (Media Access Control) are 6 bytes in hexadecimal format</li>
<li class="whitespace-normal break-words" index="1">Example: B8-AC-6F-CA-2A-E6</li>
<li class="whitespace-normal break-words" index="2">First 3 bytes are manufacturer address (OUI - Organization Unit Identifier)</li>
<li class="whitespace-normal break-words" index="3">Last 3 bytes uniquely identify the device</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Ethernet Type Field</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">The type field in an Ethernet frame allows a computer to have multiple protocols operating simultaneously</li>
<li class="whitespace-normal break-words" index="1">2-byte field after the Destination and Source MAC Address</li>
<li class="whitespace-normal break-words" index="2">Indicates which protocol to send to next</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Address Resolution</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Need for Address Resolution</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Layer 2 addresses (MAC) are used for local transmissions between directly connected hardware devices</li>
<li class="whitespace-normal break-words" index="1">Layer 3 addresses (IP) allow for indirectly connected devices on different networks</li>
<li class="whitespace-normal break-words" index="2">When sending a request using IP, it is sent one hop at a time, from one physical network to the next</li>
<li class="whitespace-normal break-words" index="3">At each hop, actual transmission occurs using MAC addresses</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Address Resolution Protocol (ARP)</h3>
<p class="whitespace-pre-wrap break-words">Translation from a computer's IP address to an equivalent hardware address is known as address resolution. ARP involves encoding the IP address of the intended recipient in a broadcast message, which is sent on a local network to allow the intended recipient to respond with its data link layer address.</p>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">ARP Order of Request</h4>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">An ARP transaction begins when a source device on an IP network has an IP datagram to send</li>
<li class="whitespace-normal break-words" index="1">It must first decide whether the destination device is on the local or a distant network</li>
<li class="whitespace-normal break-words" index="2">If local, it will broadcast asking for the MAC address of the destination's IP</li>
<li class="whitespace-normal break-words" index="3">If distant, it will broadcast asking for the MAC address of the default gateway's (router) IP</li>
</ol>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">ARP Addresses</h4>
<p class="whitespace-pre-wrap break-words">Four different addresses are involved in each message:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Sender Hardware Address: Layer 2 address of the sender</li>
<li class="whitespace-normal break-words" index="1">Sender Protocol Address: Layer 3 (IP) address of the sender</li>
<li class="whitespace-normal break-words" index="2">Target Hardware Address: Layer 2 address of the target</li>
<li class="whitespace-normal break-words" index="3">Target Protocol Address: Layer 3 (IP) address of the target</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">ARP and Performance/Efficiency</h4>
<p class="whitespace-pre-wrap break-words">Bandwidth Issues:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Each ARP message ties up the local network</li>
<li class="whitespace-normal break-words" index="1">ARP messages aren't large, but sending them for every hop would be inefficient</li>
</ul>
<p class="whitespace-pre-wrap break-words">Performance Issues:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Sending system has to wait for answer</li>
<li class="whitespace-normal break-words" index="1">ARP Request messages are broadcasted, requiring CPU time from every device</li>
</ul>
<p class="whitespace-pre-wrap break-words">Solution: ARP caching</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Reduces network traffic and ensures resolution of commonly used addresses is fast</li>
<li class="whitespace-normal break-words" index="1">ARP maintains a small table of bindings in memory as a cache</li>
<li class="whitespace-normal break-words" index="2">The oldest entry is removed when the table is full or an entry has not been updated for a long period</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">ARP Cache</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Kept in memory on most operating systems</li>
<li class="whitespace-normal break-words" index="1">On Windows, use <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">arp -a</code> to view the table contents</li>
<li class="whitespace-normal break-words" index="2">Modern operating systems set a random initial timeout between 15-45 seconds</li>
<li class="whitespace-normal break-words" index="3">If communication continues, the timeout can extend to a few minutes</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Internet Protocol (IP)</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Primary Functions</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Addressing</strong>: Mechanism to identify both the network address and unique host address</li>
<li class="whitespace-normal break-words" index="1"><strong>Routing/Indirect Delivery</strong>: When the destination is on a distant network, datagrams must be delivered indirectly using routers</li>
<li class="whitespace-normal break-words" index="2"><strong>Fragmentation and Reassembly</strong>: IP can fragment datagrams into pieces when necessary due to physical layer limits, and reassemble them at the destination</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">IP Header Fields</h3>
<p class="whitespace-pre-wrap break-words">Important fields include:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Version: IPv4 or IPv6</li>
<li class="whitespace-normal break-words" index="1">Header Length: Multiply by 4 to get byte count</li>
<li class="whitespace-normal break-words" index="2">TTL: Time-To-Live</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Time-To-Live (TTL)</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Prevents packets from roaming forever</li>
<li class="whitespace-normal break-words" index="1">Value set when datagram is created (max 255)</li>
<li class="whitespace-normal break-words" index="2">Decreased by one as it passes each router</li>
<li class="whitespace-normal break-words" index="3">If it reaches 0, the router discards it and may send an ICMP TTL expired message</li>
<li class="whitespace-normal break-words" index="4">Default TTL value is usually 64 or 128</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Routing</h2>
<p class="whitespace-pre-wrap break-words">Routers transfer packets between different networks:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">IP networks use the Net ID portion of the IP address to identify specific networks</li>
<li class="whitespace-normal break-words" index="1">Having no routers would be like having no post offices - only one zip code for the entire network</li>
<li class="whitespace-normal break-words" index="2">All systems would be in the same broadcast domain</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Switching and Routing Tables</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Switching</strong> (Layer 2):
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Looks at Layer 2 headers and tracks MAC addresses and their ports</li>
<li class="whitespace-normal break-words" index="1">Forwards packets to appropriate ports based on MAC</li>
</ul>
</li>
<li class="whitespace-normal break-words" index="1"><strong>Routing</strong> (Layer 3):
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Builds table of Network IDs and the IP of the next router in that direction</li>
<li class="whitespace-normal break-words" index="1">Inspects packets for NetID of IP address and forwards to next router</li>
<li class="whitespace-normal break-words" index="2">Only needs to know the next router, not the whole path</li>
</ul>
</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Routing Tables</h3>
<p class="whitespace-pre-wrap break-words">At minimum, router tables need:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Network Address: The address of a network</li>
<li class="whitespace-normal break-words" index="1">Subnet Mask: To know how many bits are in the Net ID</li>
<li class="whitespace-normal break-words" index="2">Next Hop: IP address of a neighboring router</li>
<li class="whitespace-normal break-words" index="3">Interface: Which of the router's physical interfaces to use</li>
</ul>
<p class="whitespace-pre-wrap break-words">May also contain data like distance (how many hops) and preference for multiple entries.</p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Building Routing Tables</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Static</strong>: Network admins manually configure routes
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Example: <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">ip route 192.168.4.0 255.255.255.0 192.168.3.2 FA0/1</code></li>
<li class="whitespace-normal break-words" index="1">Does not scale well for large networks</li>
</ul>
</li>
<li class="whitespace-normal break-words" index="1"><strong>Dynamic</strong>: Protocols allow routers to exchange routing information</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">RIP v2 (Routing Information Protocol)</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Routers broadcast their routing tables</li>
<li class="whitespace-normal break-words" index="1">Other routers listen and update their tables</li>
<li class="whitespace-normal break-words" index="2">Tables typically sent every 30-60 seconds</li>
<li class="whitespace-normal break-words" index="3">Routing preference based solely on hops (distance vector protocol)</li>
<li class="whitespace-normal break-words" index="4">Advantages: Easy to configure, good for simple/small networks</li>
<li class="whitespace-normal break-words" index="5">Disadvantages: Noisy (lots of broadcasts), slow to converge, doesn't scale well</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Link State Routing Protocols</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">More scalable method for IGP (Interior Gateway Protocol)</li>
<li class="whitespace-normal break-words" index="1">Routers identify their neighbors</li>
<li class="whitespace-normal break-words" index="2">After initial convergence, only send Hello messages and Link State updates</li>
<li class="whitespace-normal break-words" index="3">Uses advanced route-selection metrics (notably bandwidth)</li>
<li class="whitespace-normal break-words" index="4">Open Shortest Path First (OSPF) is the most popular IGP</li>
<li class="whitespace-normal break-words" index="5">Adjacent routers send "Hello" messages every 10 seconds</li>
<li class="whitespace-normal break-words" index="6">Changes propagate through Link State Advertisements (LSAs)</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Network Address Translation (NAT)</h2>
<p class="whitespace-pre-wrap break-words">NAT remaps one IP address space into another by modifying network address information in IP datagram packet headers.</p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">NAT and the Enterprise</h3>
<p class="whitespace-pre-wrap break-words">For example, a medical center with:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">ISP-provided public IP network: 210.84.27.0/24 (254 public IPs)</li>
<li class="whitespace-normal break-words" index="1">Thousands of clients that need internet access</li>
</ul>
<p class="whitespace-pre-wrap break-words">NAT helps by allowing clients to share public IPs:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Clients make outbound connections</li>
<li class="whitespace-normal break-words" index="1">NAT router translates private-to-public IPs</li>
<li class="whitespace-normal break-words" index="2">NAT router tracks translations for return packets</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">IP Masquerading</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Common type of NAT used in labs</li>
<li class="whitespace-normal break-words" index="1">Used on "client" networks making outbound connections</li>
<li class="whitespace-normal break-words" index="2">"Hides" networks with private addresses</li>
<li class="whitespace-normal break-words" index="3">The private source IP address is changed to a public IP address</li>
<li class="whitespace-normal break-words" index="4">Enables communication only when conversation originates inside the masqueraded network</li>
<li class="whitespace-normal break-words" index="5">Masquerading routers maintain stateful translation tables</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Port Address Translation (PAT)</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Common implementation of IP Masquerading NAT</li>
<li class="whitespace-normal break-words" index="1">Permits multiple devices on a LAN to be mapped to a single public IP</li>
<li class="whitespace-normal break-words" index="2">Primary goal: Conserve IP addresses</li>
<li class="whitespace-normal break-words" index="3">Secondary goal: Masquerading</li>
<li class="whitespace-normal break-words" index="4">Widely used in enterprises for client/wireless subnets and by ISPs for home networks</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">How PAT Works</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">PAT devices use source TCP port numbers to track different sessions</li>
<li class="whitespace-normal break-words" index="1">For client-to-server packets:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Destination port is the service (22/SSH, 80/HTTP)</li>
<li class="whitespace-normal break-words" index="1">Source port is "ephemeral" (1-65535)</li>
<li class="whitespace-normal break-words" index="2">PAT router uses source port to track sessions</li>
<li class="whitespace-normal break-words" index="3">PAT router maintains a translation table</li>
</ul>
</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Key NAT Takeaways</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Like a router rewriting the Layer 2 header at every hop</li>
<li class="whitespace-normal break-words" index="1">A NAT router also rewrites the Layer 3 header with a new source IP</li>
<li class="whitespace-normal break-words" index="2">The router builds a table to track translations for proper routing of response packets</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">IP Addressing</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">IP Address Structure</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">32-bit number - a string of 32 1's and 0's</li>
<li class="whitespace-normal break-words" index="1">Displayed as four 8-bit numbers with dots (dotted decimal notation)</li>
<li class="whitespace-normal break-words" index="2">Each 8-bit number is called an octet</li>
<li class="whitespace-normal break-words" index="3">Example:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Computer sees: 10000001101010100001001011011100</li>
<li class="whitespace-normal break-words" index="1">Humans see: 129.170.18.220</li>
</ul>
</li>
</ul>
<p class="whitespace-pre-wrap break-words">An IP address includes both:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Network ID (like a zip code) - always at the beginning of the address</li>
<li class="whitespace-normal break-words" index="1">Host ID (like a street address) - the remainder</li>
</ul>
<p class="whitespace-pre-wrap break-words">The tricky part:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">IP address is always 32 bits but the Net ID can be different lengths (8-30 bits)</li>
<li class="whitespace-normal break-words" index="1">Host ID is whatever is left over</li>
<li class="whitespace-normal break-words" index="2">Subnet mask defines how many bits are in the Net ID</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Subnet Mask</h3>
<p class="whitespace-pre-wrap break-words">The subnet mask uses 1 and 0 bits to indicate:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Network portion (1)</li>
<li class="whitespace-normal break-words" index="1">Host portion (0)</li>
</ul>
<p class="whitespace-pre-wrap break-words">Example:</p>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="Copy to clipboard" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre-wrap; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>IP Address: 172.16.4.35 / 24
</span></span><span>Host  172.16.4.35   10101100 00010000 00000100 00100011
</span><span>Mask  255.255.255.0  11111111 11111111 11111111 00000000</span></code></pre></div></div></pre>
<p class="whitespace-pre-wrap break-words">Subnet Mask Values Within an Octet:</p>
<pre class="font-styrene border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Mask (Decimal) | Mask (Binary) | Network Bits | Host Bits
-- | -- | -- | --
0 | 00000000 | 0 | 8
128 | 10000000 | 1 | 7
192 | 11000000 | 2 | 6
224 | 11100000 | 3 | 5
240 | 11110000 | 4 | 4
248 | 11111000 | 5 | 3
252 | 11111100 | 6 | 2
254 | 11111110 | 7 | 1
255 | 11111111 | 8 | 0

</pre>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">IPv6</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">IPv6 Features</h3>
<p class="whitespace-pre-wrap break-words">IPv6 retains many successful features of IPv4:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Connectionless (not bound to route)</li>
<li class="whitespace-normal break-words" index="1">Header contains maximum hop count</li>
<li class="whitespace-normal break-words" index="2">But IPv6 changes all the details</li>
</ul>
<p class="whitespace-pre-wrap break-words">Key differences:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Address Size</strong>: 128 bits instead of 32 bits</li>
<li class="whitespace-normal break-words" index="1"><strong>Header Format</strong>: Completely different from IPv4</li>
<li class="whitespace-normal break-words" index="2"><strong>Extension Headers</strong>: Uses a standard header with extension headers for optional protocol data</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">IPv6 Base Header Format</h3>
<p class="whitespace-pre-wrap break-words">Although twice as large as IPv4 (40 bytes), the IPv6 base header contains fewer fields:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">VERS (Version 6)</li>
<li class="whitespace-normal break-words" index="1">TRAFFIC CLASS: Specifies traffic class (differentiated services)</li>
<li class="whitespace-normal break-words" index="2">PAYLOAD LENGTH: Similar to IPv4's packet length field</li>
<li class="whitespace-normal break-words" index="3">HOP LIMIT: Corresponds to IPv4's TIME-TO-LIVE field</li>
<li class="whitespace-normal break-words" index="4">FLOW LABEL: Associates datagrams with particular paths</li>
<li class="whitespace-normal break-words" index="5">NEXT HEADER: Specifies type of information following the current header</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">IPv6 Packet Formats</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Fixed, constant format 40-byte base header</li>
<li class="whitespace-normal break-words" index="1">Optional extension headers</li>
<li class="whitespace-normal break-words" index="2">Payload (data)</li>
<li class="whitespace-normal break-words" index="3">All encapsulated within a Data Link layer frame</li>
<li class="whitespace-normal break-words" index="4">Fixed-size header reduces processing time</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">IPv6 Notation</h3>
<p class="whitespace-pre-wrap break-words">IPv6 uses colon hexadecimal notation:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Each group of 16 bits written in hex with colons separating groups</li>
<li class="whitespace-normal break-words" index="1">Example: 69DC:8864:FFFF:FFFF:0:1280:8C0A<div></div></li>
</ul>
<p class="whitespace-pre-wrap break-words">Notation shortcuts:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Leading zeros can be omitted in each field</li>
<li class="whitespace-normal break-words" index="1">Double colon (::) can be used once to replace multiple fields of zeros (Zero Compression)</li>
<li class="whitespace-normal break-words" index="2">Example: fe80:0:0:0:200:f8ff:fe21:67cf can be written as fe80::200:f8ff:fe21:67cf</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">IPv6 Address Structure</h3>
<p class="whitespace-pre-wrap break-words">IPv6 addresses typically have two logical parts:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">64-bit network prefix for routing
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">48 bits: Routing Prefix assigned to organization</li>
<li class="whitespace-normal break-words" index="1">16 bits: For subnetting within organization</li>
</ul>
</li>
<li class="whitespace-normal break-words" index="1">64-bit interface identifier for hosts</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">IPv6 Subnetting</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">16 bits for Subnet ID equals IPv4's Class B Network (65+ thousand subnets)</li>
<li class="whitespace-normal break-words" index="1">64 bits recommended for host addresses (required for auto-configuration)</li>
<li class="whitespace-normal break-words" index="2">IPv6 subnetting works like Variable Length Subnet Masking in IPv4</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">IPv6 Netmask</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">CIDR notation is effective (no real boundaries)</li>
<li class="whitespace-normal break-words" index="1">Examples:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">1090::9:900:210D:325F/60 (60 bits for network, 68 for host)</li>
<li class="whitespace-normal break-words" index="1">fe80:0:0:0:200:f8ff:fe21:67cf/24 (24 bits for network, 104 for host)</li>
</ul>
</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Example Network</h3>
<p class="whitespace-pre-wrap break-words">Champlain College assigned the Prefix: 2620:E4<div></div>/48
Can create subnets:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">2620:E4:C000:1:x:x:x<div></div></li>
<li class="whitespace-normal break-words" index="1">2620:E4:C000:2:x:x:x<div></div></li>
<li class="whitespace-normal break-words" index="2">...</li>
<li class="whitespace-normal break-words" index="3">2620:E4:C000:FFFF:x:x:x<div></div></li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Other Differences Between IPv6 and IPv4</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">IPv6 doesn't use Layer 3 broadcasts (no special network broadcast address)</li>
<li class="whitespace-normal break-words" index="1">No ARP: Uses Neighbor Discovery and Router Advertisements/Solicitations</li>
<li class="whitespace-normal break-words" index="2">ICMPv6:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Critical to IPv6 network function</li>
<li class="whitespace-normal break-words" index="1">Supports Neighbor Discovery, Router Solicitation/Advertisements, and Link-Local Addresses</li>
</ul>
</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Transmission Control Protocol (TCP)</h2>
<p class="whitespace-pre-wrap break-words">TCP is a Layer 4 protocol that improves upon "best effort" delivery when needed.</p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP Services for Applications</h3>
<p class="whitespace-pre-wrap break-words">TCP features:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Connection Orientation</strong>: Application must request a connection to a destination</li>
<li class="whitespace-normal break-words" index="1"><strong>Point-to-Point Communication</strong>: Each TCP connection has exactly two endpoints</li>
<li class="whitespace-normal break-words" index="2"><strong>Complete Reliability</strong>: Guarantees data delivery completely and in order</li>
<li class="whitespace-normal break-words" index="3"><strong>Full Duplex Communication</strong>: Allows data to flow in either direction simultaneously</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Key TCP Features</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Connection-Oriented</strong>: 3-way handshake and session teardown</li>
<li class="whitespace-normal break-words" index="1"><strong>Sequencing</strong>: Tracking data order in both directions</li>
<li class="whitespace-normal break-words" index="2"><strong>Reliability</strong>: Acknowledging packet receipt to detect and resend missing packets</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP 3-Way Handshake</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Reliable connection startup using a 3-way handshake</li>
<li class="whitespace-normal break-words" index="1">Each side sends a control message with initial buffer size and sequence number</li>
<li class="whitespace-normal break-words" index="2">The handshake ensures TCP won't open/close a connection until both ends agree</li>
</ul>
<p class="whitespace-pre-wrap break-words">Connection Establishment sequence:</p>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">SEQ=0, ACK=0</li>
<li class="whitespace-normal break-words" index="1">SEQ=0, ACK=1</li>
<li class="whitespace-normal break-words" index="2">SEQ=1, ACK=1</li>
</ol>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP Flags</h3>
<p class="whitespace-pre-wrap break-words">TCP flags in the header:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">URG: Bit 106</li>
<li class="whitespace-normal break-words" index="1">ACK: 107</li>
<li class="whitespace-normal break-words" index="2">PSH: 108</li>
<li class="whitespace-normal break-words" index="3">RST: 109</li>
<li class="whitespace-normal break-words" index="4">SYN: 110</li>
<li class="whitespace-normal break-words" index="5">FIN: 111</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP Header</h3>
<p class="whitespace-pre-wrap break-words">Source and Destination Port:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">16-bit numbers (0-65,535)</li>
<li class="whitespace-normal break-words" index="1">Source Port identifies the sending application</li>
<li class="whitespace-normal break-words" index="2">Destination Port identifies the receiving application</li>
</ul>
<p class="whitespace-pre-wrap break-words">Sequence and Acknowledgement:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">32-bit numbers to track communication</li>
<li class="whitespace-normal break-words" index="1">Sequence tracks what's being sent in that direction</li>
<li class="whitespace-normal break-words" index="2">Acknowledgement tracks what's been received in that direction</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP Sequence Numbers</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Each end generates a random 32-bit initial sequence number</li>
<li class="whitespace-normal break-words" index="1">Sequence numbers increase based on bytes sent</li>
<li class="whitespace-normal break-words" index="2">Using bytes allows packets to be placed in correct order when received</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP Acknowledgement Numbers</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Acknowledgement numbers indicate what has been received</li>
<li class="whitespace-normal break-words" index="1">Equals initial SEQ# plus all bytes received</li>
<li class="whitespace-normal break-words" index="2">Acknowledgements don't have to be sent for every packet received</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP Connection Termination</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Graceful shutdown ensures both sides agree to close the connection</li>
<li class="whitespace-normal break-words" index="1">Open connections can be security risks</li>
<li class="whitespace-normal break-words" index="2">FIN flag used to close connections</li>
<li class="whitespace-normal break-words" index="3">FIN and ACK sent in each direction to guarantee all data arrived before termination</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP Flow Control: Congestion</h3>
<p class="whitespace-pre-wrap break-words">Congestion results in delay:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">If persistent, devices run out of memory and discard packets</li>
<li class="whitespace-normal break-words" index="1">Retransmission recovers lost packets but adds more traffic</li>
<li class="whitespace-normal break-words" index="2">TCP avoids congestion collapse by monitoring the network and reacting quickly</li>
<li class="whitespace-normal break-words" index="3">Uses sliding window and retransmission optimizations</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP Sliding Windows</h3>
<p class="whitespace-pre-wrap break-words">General principles:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Receiver indicates how many bytes it can handle</li>
<li class="whitespace-normal break-words" index="1">Sender knows how many bytes it can send</li>
<li class="whitespace-normal break-words" index="2">Sender knows how many bytes to send between acknowledgements</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">TCP Window Size</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Set in the 16-bit "Window" field in TCP header</li>
<li class="whitespace-normal break-words" index="1">Tells sender how much data can be sent before acknowledgment</li>
<li class="whitespace-normal break-words" index="2">If receiver can't process data quickly enough, it reduces window size</li>
<li class="whitespace-normal break-words" index="3">This alerts sender to reduce data flow or allow receiver to clear buffer</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP Zero Window</h3>
<p class="whitespace-pre-wrap break-words">When a client advertises zero window size:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">TCP receive buffer is full</li>
<li class="whitespace-normal break-words" index="1">Processor may be busy or stuck</li>
<li class="whitespace-normal break-words" index="2">When client resumes data processing, it sends a TCP Window Update</li>
<li class="whitespace-normal break-words" index="3">Zero Window indicates network performance issues</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP Adaptive Retransmission</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Fixed timeout not suitable for Internet</li>
<li class="whitespace-normal break-words" index="1">TCP makes retransmission adaptive</li>
<li class="whitespace-normal break-words" index="2">Uses weighted moving average of RTT (Round Trip Time)</li>
<li class="whitespace-normal break-words" index="3">Helps reset retransmission timer if delay returns to lower value</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">User Datagram Protocol (UDP)</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Used by applications not requiring reliability, acknowledgment, or flow control</li>
<li class="whitespace-normal break-words" index="1">Simple and fast</li>
<li class="whitespace-normal break-words" index="2">Provides only transport layer addressing (UDP ports) and optional checksum</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Why Use UDP</h3>
<p class="whitespace-pre-wrap break-words">When performance is more important than completeness:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Streaming (humans only notice significant disruptions)</li>
<li class="whitespace-normal break-words" index="1">Retransmissions not helpful for past points in streams</li>
</ul>
<p class="whitespace-pre-wrap break-words">For short exchanges:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Simple request/reply (like DNS)</li>
</ul>
<p class="whitespace-pre-wrap break-words">For applications handling reliability in upper layers:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Some modern protocols use UDP and add TCP features in upper protocols</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">UDP Header</h3>
<p class="whitespace-pre-wrap break-words">UDP is simple with a minimal header</p>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Layer 4 Addressing</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Software Addressing</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">TCP and UDP use ports and sockets for virtual software addressing</li>
<li class="whitespace-normal break-words" index="1">Enables multiple applications to function simultaneously on an IP device</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Process Multiplexing/Demultiplexing</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Different applications communicate between client and server</li>
<li class="whitespace-normal break-words" index="1">Multiplexed for transmission using the same IP and physical connection</li>
<li class="whitespace-normal break-words" index="2">Received data is demultiplexed to appropriate applications</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">TCP/UDP Ports</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Source and destination port numbers in TCP/UDP headers</li>
<li class="whitespace-normal break-words" index="1">16-bit fields allow 65,535 possible ports</li>
<li class="whitespace-normal break-words" index="2">Each port identifies a particular software process</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Ports and Client-Server Model</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Clients initiate communication</li>
<li class="whitespace-normal break-words" index="1">Clients need to know server port numbers</li>
<li class="whitespace-normal break-words" index="2">Servers use well-known/registered port numbers</li>
<li class="whitespace-normal break-words" index="3">Example: web server uses port 80</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Client (Ephemeral) Ports</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Clients don't need "known" ports</li>
<li class="whitespace-normal break-words" index="1">Can pick random ports for initial requests</li>
<li class="whitespace-normal break-words" index="2">Servers use this port for responses</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Sockets</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Combination of IP address and port number</li>
<li class="whitespace-normal break-words" index="1">Notation: &lt;IP Address&gt;:&lt;Port Number&gt;</li>
<li class="whitespace-normal break-words" index="2">Example: 41.199.222.3:80 for HTTP server</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Socket Pair</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Uniquely identifies each connection</li>
<li class="whitespace-normal break-words" index="1">Contains four elements:
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Client IP address</li>
<li class="whitespace-normal break-words" index="1">Client port</li>
<li class="whitespace-normal break-words" index="2">Server IP address</li>
<li class="whitespace-normal break-words" index="3">Server port</li>
</ol>
</li>
<li class="whitespace-normal break-words" index="2">Example: 41.199.22.3:80 and 177.41.72.6:3022</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">DHCP (Dynamic Host Configuration Protocol)</h2>
<p class="whitespace-pre-wrap break-words">Network configuration information needed:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">IP Address</li>
<li class="whitespace-normal break-words" index="1">Subnet Mask</li>
<li class="whitespace-normal break-words" index="2">Default Gateway/Router</li>
<li class="whitespace-normal break-words" index="3">DNS Server Address</li>
</ul>
<p class="whitespace-pre-wrap break-words">DHCP assigns this information automatically.</p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">DHCP Operations</h3>
<p class="whitespace-pre-wrap break-words">Two primary phases:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Initialization Process</strong>: Clients request, receive, and confirm IP address assignment</li>
<li class="whitespace-normal break-words" index="1"><strong>Renewal Process</strong>: Clients coordinate with DHCP server to continue using assigned IP</li>
</ul>
<p class="whitespace-pre-wrap break-words">DHCP uses UDP:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">UDP port 67 for server</li>
<li class="whitespace-normal break-words" index="1">UDP port 68 for client</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">DHCP Initialization (DORA)</h3>
<p class="whitespace-pre-wrap break-words">Four phases:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Discover</strong>: Client attempts to discover a DHCP server</li>
<li class="whitespace-normal break-words" index="1"><strong>Offer</strong>: IP lease offer from server to client</li>
<li class="whitespace-normal break-words" index="2"><strong>Request</strong>: Client requests to use the IP lease</li>
<li class="whitespace-normal break-words" index="3"><strong>Acknowledgement</strong>: Server confirms lease acceptance</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Discover Packet</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Client has no IP and doesn't know the network</li>
<li class="whitespace-normal break-words" index="1">"Shout into the wilderness"</li>
<li class="whitespace-normal break-words" index="2">Layer 2: Destination MAC is FF:FF:FF:FF:FF<div></div> (global broadcast), Source MAC is client's</li>
<li class="whitespace-normal break-words" index="3">Layer 3: Destination IP is 255.255.255.255 (global broadcast), Source IP is 0.0.0.0</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Offer Packet</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Sent from server to client</li>
<li class="whitespace-normal break-words" index="1">Includes valid IP addresses</li>
<li class="whitespace-normal break-words" index="2">Server communicates using client's hardware address</li>
<li class="whitespace-normal break-words" index="3">Includes offered IP as destination in IP header</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Request Packet</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Sent from client to server</li>
<li class="whitespace-normal break-words" index="1">Requesting to use the offered IP address</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Acknowledgement Packet</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Final step</li>
<li class="whitespace-normal break-words" index="1">Server confirms IP address for client</li>
<li class="whitespace-normal break-words" index="2">Records information in its database</li>
<li class="whitespace-normal break-words" index="3">Client can now communicate on the network</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">DHCP Lease Duration</h3>
<p class="whitespace-pre-wrap break-words">Depends on network needs:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Highly static subnets (lab systems): Hours or days
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Reduces broadcast traffic and address changes</li>
</ul>
</li>
<li class="whitespace-normal break-words" index="1">Highly dynamic subnets (dining hall wireless): Minutes
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Prevents holding leases after clients leave</li>
</ul>
</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">DHCP Renewal and Rebinding</h3>
<p class="whitespace-pre-wrap break-words">Operations:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Renewal</strong>: Client requests continued use of its lease
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">T1 (default 50% of lease period): Client unicasts to server holding lease</li>
<li class="whitespace-normal break-words" index="1">If server responds with DHCPACK, lease is renewed</li>
</ul>
</li>
<li class="whitespace-normal break-words" index="1"><strong>Rebinding</strong>: If no response from original server
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">T2 (default 87.5% of lease period): Client broadcasts requests to any DHCP server</li>
</ul>
</li>
<li class="whitespace-normal break-words" index="2"><strong>Expiration</strong>: If lease expires with no response
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Client releases IP and TCP/IP stops except for DHCPDISCOVER broadcasts</li>
</ul>
</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">DHCP Header Fields</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">OpCode: Request or reply indicator</li>
<li class="whitespace-normal break-words" index="1">Hardware Type: Type of hardware address</li>
<li class="whitespace-normal break-words" index="2">Hardware Length: Length of hardware address</li>
<li class="whitespace-normal break-words" index="3">Hops: Used by relay agents</li>
<li class="whitespace-normal break-words" index="4">Transaction ID: Random number to pair requests with responses</li>
<li class="whitespace-normal break-words" index="5">Seconds Elapsed: Time since first request</li>
<li class="whitespace-normal break-words" index="6">Flags: Traffic types client can accept</li>
<li class="whitespace-normal break-words" index="7">Client IP Address: Derived from Your IP Address field</li>
<li class="whitespace-normal break-words" index="8">Your IP Address: IP offered by DHCP server</li>
<li class="whitespace-normal break-words" index="9">Server IP Address: DHCP server's IP</li>
<li class="whitespace-normal break-words" index="10">Gateway IP Address: Default gateway</li>
<li class="whitespace-normal break-words" index="11">Client Hardware Address: Client's MAC</li>
<li class="whitespace-normal break-words" index="12">Server Host Name: Optional</li>
<li class="whitespace-normal break-words" index="13">Boot File: Optional</li>
<li class="whitespace-normal break-words" index="14">Options: Expands DHCP packet features</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Domain Name System (DNS)</h2>
<p class="whitespace-pre-wrap break-words">The distributed, hierarchical naming structure for Internet systems:</p>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Root Servers</li>
<li class="whitespace-normal break-words" index="1">Top-level-domain Servers (TLD)</li>
<li class="whitespace-normal break-words" index="2">Authoritative Servers</li>
</ol>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Resource Records (RRs)</h3>
<p class="whitespace-pre-wrap break-words">Authoritative servers contain records for their domains:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Name (Fully-qualified Domain Name)</li>
<li class="whitespace-normal break-words" index="1">Type (Record type)</li>
<li class="whitespace-normal break-words" index="2">TTL (Time in seconds for caching)</li>
<li class="whitespace-normal break-words" index="3">Value (What the FQDN resolves to)</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Resource Record Types</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Type A</strong>: Maps hostname to IP address</li>
<li class="whitespace-normal break-words" index="1"><strong>Type NS</strong>: Maps domain to authoritative name server</li>
<li class="whitespace-normal break-words" index="2"><strong>Type CNAME</strong>: Maps alias to canonical name</li>
<li class="whitespace-normal break-words" index="3"><strong>Type MX</strong>: Maps domain to mail server</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">DNS Resolution Techniques</h3>
<p class="whitespace-pre-wrap break-words">Two methods:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Iterative</strong>: Server responds with the name of another server</li>
<li class="whitespace-normal break-words" index="1"><strong>Recursive</strong>: Server sends requests to other servers and returns results to client</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">DNS Protocol</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Request/Response Protocol</li>
<li class="whitespace-normal break-words" index="1">Uses short messages suitable for UDP</li>
<li class="whitespace-normal break-words" index="2">ID Number matches queries with responses</li>
<li class="whitespace-normal break-words" index="3">Primarily uses UDP port 53 for server, ephemeral port for client</li>
<li class="whitespace-normal break-words" index="4">Some activities (zone transfers) use TCP port 53</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">DNS Header</h3>
<p class="whitespace-pre-wrap break-words">Key fields:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Identifier (ID Number): Associates queries with responses</li>
<li class="whitespace-normal break-words" index="1">Q/R: Query or Response indicator</li>
<li class="whitespace-normal break-words" index="2">AA: Authoritative Answer flag</li>
<li class="whitespace-normal break-words" index="3">RD: Recursion Desired</li>
<li class="whitespace-normal break-words" index="4">RA: Recursion Available</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">DNS Caching</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Reduces need to repeatedly ask the same questions</li>
<li class="whitespace-normal break-words" index="1">DNS Records include TTL (Time-to-Live) value</li>
<li class="whitespace-normal break-words" index="2">TTL tells recursive servers/resolvers how long to cache records</li>
<li class="whitespace-normal break-words" index="3">System admins strategically plan TTLs to balance:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Query volume (longer TTL)</li>
<li class="whitespace-normal break-words" index="1">Propagation speed for changes (shorter TTL)</li>
</ul>
</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Virtual LANs (VLANs)</h2>
<p class="whitespace-pre-wrap break-words">A VLAN is:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">A group of devices configured to communicate as if attached to the same wire</li>
<li class="whitespace-normal break-words" index="1">Located on different LAN segments</li>
<li class="whitespace-normal break-words" index="2">Based on logical rather than physical connections</li>
<li class="whitespace-normal break-words" index="3">Extremely flexible</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">VLANs and Layer 3</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Traffic cannot pass directly between VLANs within a switch</li>
<li class="whitespace-normal break-words" index="1">To interconnect VLANs, routers or Layer 3 switches are needed</li>
<li class="whitespace-normal break-words" index="2">VLANs are often associated with IP subnets</li>
<li class="whitespace-normal break-words" index="3">Traffic between VLANs must be routed</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">VLANs as VLSM Implementation</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">After subnetting an organization, the scheme must be implemented on physical infrastructure</li>
<li class="whitespace-normal break-words" index="1">VLANs keep devices on separate networks even when physically adjacent</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">VLANs and Switch Interfaces</h3>
<p class="whitespace-pre-wrap break-words">Switch ports need VLAN configuration:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Access</strong>: For end-devices, assigned a single VLAN</li>
<li class="whitespace-normal break-words" index="1"><strong>Trunk</strong>: Carry multiple VLANs, connect switches
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Trunk ports "tag" packets with VLAN ID</li>
<li class="whitespace-normal break-words" index="1">VLAN IDs must be consistent across switches</li>
</ul>
</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">VLAN Tagging</h3>
<p class="whitespace-pre-wrap break-words">How trunk ports identify VLAN membership:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">"Tag" added to Ethernet header with VLAN ID</li>
<li class="whitespace-normal break-words" index="1">Untagged packets assumed to be on "Native" VLAN</li>
<li class="whitespace-normal break-words" index="2">Native VLAN is a default VLAN defined by admin</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">IEEE 802.1Q (Dot1q)</h3>
<p class="whitespace-pre-wrap break-words">Common VLAN tagging standard:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">802.1Q header inserted into Ethernet frame before crossing trunk ports</li>
<li class="whitespace-normal break-words" index="1">32-bit header (4 byte):
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">16 bits: Tag Protocol ID (0x8100)</li>
<li class="whitespace-normal break-words" index="1">16 bits: Tag Control Information including:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="2">
<li class="whitespace-normal break-words" index="0">3 bits: Priority Code Point</li>
<li class="whitespace-normal break-words" index="1">1 bit: Drop Eligible Indicator</li>
<li class="whitespace-normal break-words" index="2">12 bits: VLAN ID (allows up to 4,094 VLANs)</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Web Technologies</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Foundation of the Web</h3>
<p class="whitespace-pre-wrap break-words">Three foundations:</p>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Consistent Formatting</strong>: HyperText Markup Language (HTML)</li>
<li class="whitespace-normal break-words" index="1"><strong>Addressing Scheme</strong>: Uniform Resource Locator (URLs)</li>
<li class="whitespace-normal break-words" index="2"><strong>Exchange Protocol</strong>: HyperText Transfer Protocol (HTTP)</li>
</ol>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">HTTP and TCP</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">HTTP relies on TCP/IP for network communications</li>
<li class="whitespace-normal break-words" index="1">TCP provides reliable, connection-oriented transmission</li>
<li class="whitespace-normal break-words" index="2">TCP provides sequencing and error-checking needed for HTTP</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">URLs</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Uniform Resource Locator (URL) is the most common resource identifier</li>
<li class="whitespace-normal break-words" index="1">URLs describe specific location of a resource on a particular server</li>
<li class="whitespace-normal break-words" index="2">They specify exactly how to fetch a resource from a precise location</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Absolute and Relative Paths</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Absolute paths</strong>: Include domain name
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Example: <a class="underline" href="http://www.mysite.com/graphics/image.png">http://www.mysite.com/graphics/image.png</a></li>
</ul>
</li>
<li class="whitespace-normal break-words" index="1"><strong>Relative links</strong>: Point to file or path without domain
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Example: /graphics/image.png</li>
<li class="whitespace-normal break-words" index="1">Only usable within the same site</li>
</ul>
</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Web Roots</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Paths in URLs aren't the same as filesystem paths</li>
<li class="whitespace-normal break-words" index="1">They start at the "web root" directory</li>
<li class="whitespace-normal break-words" index="2">Web root is the folder that web server software uses to publish resources
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Apache on Linux: often /var/www/html</li>
<li class="whitespace-normal break-words" index="1">IIS on Windows: often c:\InetPub</li>
</ul>
</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">HTTP Message Syntax</h3>
<p class="whitespace-pre-wrap break-words">Two types of HTTP messages:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Request messages</strong>: Request action from web server</li>
<li class="whitespace-normal break-words" index="1"><strong>Response messages</strong>: Carry results back to client</li>
</ul>
<p class="whitespace-pre-wrap break-words">Both have similar structure with start lines:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Request line</strong>: What to do (method, resource, version)</li>
<li class="whitespace-normal break-words" index="1"><strong>Response line</strong>: What happened (version, status, description)</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Response Status Codes</h4>
<p class="whitespace-pre-wrap break-words">Key status codes:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">200: OK</li>
<li class="whitespace-normal break-words" index="1">304: Not Modified</li>
<li class="whitespace-normal break-words" index="2">400: Bad Request</li>
<li class="whitespace-normal break-words" index="3">401: Unauthorized</li>
<li class="whitespace-normal break-words" index="4">403: Forbidden</li>
<li class="whitespace-normal break-words" index="5">404: File Not Found</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">HTTP Headers</h3>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Request Headers</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Host</strong>: Domain name (required in HTTP/1.1)</li>
<li class="whitespace-normal break-words" index="1"><strong>User-Agent</strong>: Information about requestor</li>
<li class="whitespace-normal break-words" index="2"><strong>Accept-Language</strong>: Preferred language</li>
<li class="whitespace-normal break-words" index="3"><strong>Accept-Encoding</strong>: Supported compressions</li>
<li class="whitespace-normal break-words" index="4"><strong>If-Modified-Since</strong>: Checks for page changes</li>
<li class="whitespace-normal break-words" index="5"><strong>Referer</strong>: Page where link was clicked</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Response Headers</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Cache-Control</strong>: Instructions for handling cached pages</li>
<li class="whitespace-normal break-words" index="1"><strong>Content-Type</strong>: Type of data returned</li>
<li class="whitespace-normal break-words" index="2"><strong>Last-Modified</strong>: When page was last changed</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">HTML Forms</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Allow user data entry</li>
<li class="whitespace-normal break-words" index="1">Can be processed by:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Browser scripts (client-side)</li>
<li class="whitespace-normal break-words" index="1">Server scripts (server-side)</li>
</ul>
</li>
<li class="whitespace-normal break-words" index="2">Enclosed in HTML <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">&lt;form&gt;</code> tag</li>
<li class="whitespace-normal break-words" index="3">Tag specifies endpoint and method (GET or POST)</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">GET vs POST Methods</h4>
<p class="whitespace-pre-wrap break-words"><strong>GET</strong>:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Sends data in URL query string</li>
<li class="whitespace-normal break-words" index="1">Example: <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">GET /test/demo_form.asp?first_name=adam&amp;last_name=goldstein HTTP/1.1</code></li>
<li class="whitespace-normal break-words" index="2">Can be cached, bookmarked, remains in history</li>
<li class="whitespace-normal break-words" index="3">Should not be used for sensitive data</li>
<li class="whitespace-normal break-words" index="4">Has length restrictions</li></ul><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><p class="whitespace-pre-wrap break-words"><strong>POST</strong>:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Sends data in request body</li>
<li class="whitespace-normal break-words" index="1">Example: <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">POST /test/demo_form.asp HTTP/1.1</code> with <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">first_name=adam&amp;last_name=goldstein</code> in body</li>
<li class="whitespace-normal break-words" index="2">Never cached, doesn't remain in history, can't be bookmarked</li>
<li class="whitespace-normal break-words" index="3">No restrictions on data length</li>
</ul>
<p class="whitespace-pre-wrap break-words">Comparison Table:</p>
<pre class="font-styrene border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Feature | GET | POST
-- | -- | --
Visibility | Data in URL | Data in request body
Caching | Can be cached | Never cached
History | Remains in browser history | Does not remain in history
Bookmarks | Can be bookmarked | Cannot be bookmarked
Data sensitivity | Not secure for sensitive data | More appropriate for sensitive data
Length restrictions | Limited by URL length | No restrictions
Use case | Simple retrievals, searches | Form submissions, uploads

</pre>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Cryptology</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Basic Terms</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Cryptography</strong>: "Lock and key" that protects data through "disguise"</li>
<li class="whitespace-normal break-words" index="1"><strong>Cryptographers</strong>: Create lock and key</li>
<li class="whitespace-normal break-words" index="2"><strong>Cryptanalysts</strong>: Attempt to remove the disguise</li>
<li class="whitespace-normal break-words" index="3"><strong>Cryptology</strong>: Study of cryptography and cryptanalysis</li>
</ul>
<p class="whitespace-pre-wrap break-words">Additional terms:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Cipher</strong>: Method to disguise text</li>
<li class="whitespace-normal break-words" index="1"><strong>Plaintext</strong>: Original text</li>
<li class="whitespace-normal break-words" index="2"><strong>Ciphertext</strong>: Disguised text</li>
<li class="whitespace-normal break-words" index="3"><strong>Encrypt</strong>: Process of disguising</li>
<li class="whitespace-normal break-words" index="4"><strong>Decrypt</strong>: Remove disguise</li>
</ul>
<p class="whitespace-pre-wrap break-words">Technical terms:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Algorithm</strong>: Step-by-step procedure for calculations</li>
<li class="whitespace-normal break-words" index="1"><strong>Key</strong>: Information that determines the output of a cryptographic algorithm</li>
<li class="whitespace-normal break-words" index="2"><strong>Hash function</strong>: Algorithm that takes a data block and returns a fixed-size bit string</li>
<li class="whitespace-normal break-words" index="3"><strong>Message Digest</strong>: Result of a hash function</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Cryptography and Computing</h3>
<p class="whitespace-pre-wrap break-words">Security goals (CIA plus NR):</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Confidentiality</strong>: Using cryptography to keep data private</li>
<li class="whitespace-normal break-words" index="1"><strong>Integrity</strong>: Ensuring data has not been altered</li>
<li class="whitespace-normal break-words" index="2"><strong>Authentication</strong>: Verifying user identity</li>
<li class="whitespace-normal break-words" index="3"><strong>Non-repudiation</strong>: Ensuring users cannot deny their actions</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Confidentiality and Crypto</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Use encryption to prevent unauthorized disclosure</li>
<li class="whitespace-normal break-words" index="1">Common applications:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Encryption of data in transit</li>
<li class="whitespace-normal break-words" index="1">Encryption of data at rest</li>
</ul>
</li>
<li class="whitespace-normal break-words" index="2">Two basic methods:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Symmetric Encryption (Secret Key)</li>
<li class="whitespace-normal break-words" index="1">Asymmetric Encryption (Public Key)</li>
</ul>
</li>
<li class="whitespace-normal break-words" index="3">Some processes combine both types</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Symmetric Encryption</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Uses a secret key (number, word, random string)</li>
<li class="whitespace-normal break-words" index="1">Applied to a message to change content</li>
<li class="whitespace-normal break-words" index="2">Can be as simple as shifting letters in the alphabet</li>
<li class="whitespace-normal break-words" index="3">Requires sender and recipient to know the secret key</li>
<li class="whitespace-normal break-words" index="4">Pros: Fast, simple, effective</li>
<li class="whitespace-normal break-words" index="5">Cons: Key exchange challenges, keeping keys private</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Asymmetric Encryption</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Also known as Public Key encryption</li>
<li class="whitespace-normal break-words" index="1">Uses "key pairs":
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Public key: Available to anyone</li>
<li class="whitespace-normal break-words" index="1">Private key: Only known by owner</li>
</ul>
</li>
<li class="whitespace-normal break-words" index="2">Messages encrypted with public key can only be decrypted by matching private key</li>
<li class="whitespace-normal break-words" index="3">Messages encrypted with private key can only be decrypted by matching public key</li>
<li class="whitespace-normal break-words" index="4">Pros: No need to exchange private/secret keys</li>
<li class="whitespace-normal break-words" index="5">Cons: Slower, requires more processing</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Data in Transit Security</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Modern techniques combine asymmetric and symmetric encryption:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Use asymmetric to start communication</li>
<li class="whitespace-normal break-words" index="1">Share a symmetric key for ongoing communication</li>
</ul>
</li>
<li class="whitespace-normal break-words" index="1">Common implementations:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">SSL (Secure Socket Layer) used by HTTPS</li>
<li class="whitespace-normal break-words" index="1">TLS (Transport Layer Security) - newer version of SSL</li>
<li class="whitespace-normal break-words" index="2">SSH (Secure Shell) - common in Linux/Unix</li>
</ul>
</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Digital Certificates</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Identifies a user or server (subject)</li>
<li class="whitespace-normal break-words" index="1">Contains information such as:
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="1">
<li class="whitespace-normal break-words" index="0">Organization name</li>
<li class="whitespace-normal break-words" index="1">Certificate issuer</li>
<li class="whitespace-normal break-words" index="2">Subject's email address and country</li>
<li class="whitespace-normal break-words" index="3">Subject's public key</li>
</ul>
</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Encryption in Transit: Complete Process</h3>
<p class="whitespace-pre-wrap break-words">SSL/TLS process:</p>

![image](https://github.com/user-attachments/assets/87383ea6-040d-4ff0-923b-96e260ce2479)


<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Systems exchange public keys (certificates)</li>
<li class="whitespace-normal break-words" index="1">Use public/private key pairs to establish encrypted tunnel</li>
<li class="whitespace-normal break-words" index="2">Create a secret key (symmetric) and send through tunnel</li>
<li class="whitespace-normal break-words" index="3">Use the secret key to encrypt data for transmission</li></ol><!--EndFragment-->
</body>
</html>
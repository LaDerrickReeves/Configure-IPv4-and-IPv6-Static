<h1>Lab: Configure IPv4 and IPv6 Static and Default Routes</h1>

<h2>Description</h2>
<p>
In this lab, I configured two Cisco routers with IPv4 and IPv6 addressing, implemented static routes, default routes, and floating static routes, then verified connectivity using routing table checks and traceroute testing. This project demonstrates hands-on experience with enterprise routing, redundancy, and network troubleshooting.
</p>

<h2>Technologies & Tools</h2>
<ul>
  <li>Cisco IOS CLI</li>
  <li>IPv4 / IPv6 Networking</li>
  <li>Static Routing</li>
  <li>Default Routing</li>
  <li>Floating Static Routes</li>
  <li>Traceroute / Ping Testing</li>
  <li>Router & Switch Hardware / NetLab</li>
</ul>

<h2>Key Skills Demonstrated</h2>
<ul>
  <li>Router hostname and security configuration</li>
  <li>IPv4 and IPv6 interface addressing</li>
  <li>Static route configuration</li>
  <li>Default gateway implementation</li>
  <li>Backup route failover configuration</li>
  <li>Routing table verification</li>
  <li>Interface shutdown testing</li>
  <li>Connectivity troubleshooting</li>
</ul>

<h2>Lab Walkthrough</h2>

<p align="center">
<b>1. Basic Router Configuration</b><br/>
I configured both routers with hostnames, encrypted passwords, login security, banners, and disabled unnecessary DNS lookups.
</p>

<pre>
enable
configure terminal
hostname R1
no ip domain-lookup
enable secret class
service password-encryption
banner motd Unauthorized access prohibited
</pre>

<p align="center">
<b>2. IPv4 and IPv6 Interface Configuration</b><br/>
I assigned IPv4 and IPv6 addresses to all router interfaces and enabled IPv6 routing.
</p>

<pre>
ipv6 unicast-routing

interface g0/0/0
ip address 172.16.1.1 255.255.255.0
ipv6 address 2001:db8:acad:2::1/64
ipv6 address fe80::1 link-local
no shutdown

interface g0/0/1
ip address 192.168.1.1 255.255.255.0
ipv6 address 2001:db8:acad:1::1/64
ipv6 address fe80::1 link-local
no shutdown
</pre>

<p align="center">
<b>3. Loopback Interface Configuration</b><br/>
I configured loopback interfaces to simulate remote networks for routing tests.
</p>

<pre>
interface loopback1
ip address 10.1.0.1 255.255.255.0
ipv6 address 2001:db8:acad:10::1/64

interface loopback2
ip address 209.165.200.225 255.255.255.224
ipv6 address 2001:db8:acad:209::1/64
</pre>

<p align="center">
<b>4. Configure IPv4 Static Routes</b><br/>
I manually created static routes so each router could reach the remote loopback networks.
</p>

<pre>
ip route 10.2.0.0 255.255.255.0 192.168.1.2
ip route 209.165.200.192 255.255.255.224 172.16.1.2
</pre>

<p align="center">
<b>5. Configure IPv4 Default and Floating Routes</b><br/>
I configured a primary default route and a backup floating static route with a higher administrative distance.
</p>

<pre>
ip route 0.0.0.0 0.0.0.0 172.16.1.2
ip route 0.0.0.0 0.0.0.0 192.168.1.2 80
</pre>

<p align="center">
<b>6. Configure IPv6 Static and Default Routes</b><br/>
I configured IPv6 routes to allow communication across remote IPv6 networks.
</p>

<pre>
ipv6 route 2001:db8:acad:11::/64 2001:db8:acad:1::2
ipv6 route ::/0 2001:db8:acad:2::2
ipv6 route ::/0 2001:db8:acad:1::2 80
</pre>

<p align="center">
<b>7. Verify Routing Tables</b><br/>
I used Cisco IOS commands to confirm all static and default routes were installed correctly.
</p>

<pre>
show ip route
show ip route static
show ipv6 route
show ipv6 route static
</pre>

<p align="center">
<b>8. Connectivity Testing</b><br/>
I tested path selection and end-to-end communication using ping and traceroute.
</p>

<pre>
ping 10.2.0.1
traceroute 10.2.0.1

ping 2001:db8:acad:11::2
traceroute 2001:db8:acad:11::2
</pre>

<p align="center">
<b>9. Failover Testing</b><br/>
I shut down the primary interface to verify the floating static route automatically became active.
</p>

<pre>
interface g0/0/0
shutdown

show ip route static
show ipv6 route static
</pre>

<h2>Security Knowledge Applied</h2>
<ul>
  <li>Used encrypted privileged EXEC passwords</li>
  <li>Configured secure console and VTY access</li>
  <li>Implemented backup routing for network resiliency</li>
  <li>Validated routing paths during link failures</li>
</ul>

<h2>Summary</h2>
<p>
This lab strengthened my networking skills by combining IPv4/IPv6 addressing, static routing, default gateways, and failover route design. It demonstrates my ability to configure Cisco routers, verify routing operations, troubleshoot connectivity issues, and build resilient enterprise network paths.
</p>

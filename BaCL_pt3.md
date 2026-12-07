# Building a CyberLab, Part 3: Appliance Configuration
<br>

This section was originally intended to focus on network emulation with EVE-NG. We *were* going to build a virtualized network environment for our virtual end-user machines to plug into, giving us a playground to experiment with routing, switching, security, and all sorts of network shenanigans. Real wizard stuff.

Except EVE-NG, as it turns out, doesn't exactly come with a collection of network appliances ready for us to use. And getting our hands on the disk images for a decent collection of routers, switches, and firewalls is infuriatingly difficult when you're trying to avoid account registrations, subscription fees, or piracy.

Whatever. We have routing capabilities at home, so we'll just build our **own** janky network appliances.

Fortunately, we don't need specialized hardware or expensive proprietary software to get started. Linux already provides most of the tools we'll need to build functional routers and switches. We'll just have to do a little assembly ourselves.

## Provisioning the Router VM

First, let's grab an Ubuntu Server ISO (https://ubuntu.com/download/server) and create a new virtual machine. We've already covered the installation process in the previous section, so I'm not going to walk through all those steps again. I will, however, mention that I'll be configuring *my* Ubuntu machine (`myRouter`) with 2048 MB of memory, 1 CPU core, and a 10 GB virtual hard disk.

Feel free to make yours a bit more robust if you'd like, but keep in mind that we'll be running several machines and appliances simultaneously in the near future, and your host machine only has so many resources to go around.

Once installation is complete, we can inspect our VM with `vboxmanage showvminfo` to make sure its configuration matches our specifications.

```bash
stone@stone:~/CyberLab$ vboxmanage showvminfo myRouter
Name:                        myRouter
...
Memory size:                 2048MB
...
Number of CPUs:              1
...
Storage Controllers:
#0: 'sata-controller', Type: IntelAhci, Instance: 0, Ports: 2 (max 30), Bootable
  Port 0, Unit 0: UUID: 95c11649-6a69-4439-a207-6d5337cdea62
    Location: "/home/stone/CyberLab/VMs/myRouter/myRouterhdd.vdi"
  Port 1, Unit 0: Empty, ejected
NIC 1:                       MAC: 0800271C89EA, Attachment: NAT, Cable connected: on (...)
NIC 2:                       disabled
NIC 3:                       disabled
NIC 4:                       disabled
...
```

Gorgeous. Our VM has the memory and processing power we asked for, and its virtual hard disk is attached. We also seem to have a network adapter enabled. Which is cool and all, but we didn't ask for that. So where did it come from?

By default, VirtualBox gives every new VM a single virtual network adapter configured to use NAT. This is why our Windows and Kali machines were able to connect to the internet without any additional networking configuration on our part.

But a single network adapter isn't going to do this machine much good. The whole point of a router is to route traffic *between* networks, right? We're going to need a few more interfaces.

Here's what I have in mind:

- **Adapter 1 – WAN:** Our internet connection. We'll leave this one configured for NAT.
- **Adapter 2 – Management:** An isolated host-only connection that lets me SSH into the router from my host machine without exposing its management interface to our other networks.
- **Adapter 3 – LAN:** Our internal network for end-user machines.
- **Adapter 4 – DMZ:** A separate network for services that we want to isolate from our internal LAN, like web servers.

Let's shut down the VM and get to work.

```bash
stone@stone:~/CyberLab$ vboxmanage controlvm myRouter poweroff
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
```

Now, let's create our management network. VirtualBox has a handy little feature called *host-only networking*, which allows our host machine and any attached virtual machines to communicate with one another without exposing that network to the outside world. Let's set one up.

```bash
stone@stone:~/CyberLab$ vboxmanage hostonlyif create
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Interface 'vboxnet0' was successfully created
stone@stone:~/CyberLab$ sudo ip link set vboxnet0 up
stone@stone:~/CyberLab$ vboxmanage list hostonlyifs
Name:            vboxnet0
GUID:            effffff9-dae8-4abf-8000-0a0027000000
DHCP:            Disabled
IPAddress:       192.168.56.1
NetworkMask:     255.255.255.0
IPV6Address:     
IPV6NetworkMaskPrefixLength: 0
HardwareAddress: 0a:00:27:00:00:00
MediumType:      Ethernet
Wireless:        No
Status:          Up
VBoxNetworkName: HostInterfaceNetworking-vboxnet0
```

Next, we'll configure each of our adapters individually. Adapter 1 is already configured for NAT, but it won't hurt to define it explicitly.

```bash
stone@stone:~/CyberLab$ vboxmanage modifyvm myRouter --nic1=nat
stone@stone:~/CyberLab$ vboxmanage modifyvm myRouter --nic2=hostonly --host-only-adapter2=vboxnet0
stone@stone:~/CyberLab$ vboxmanage modifyvm myRouter --nic3=intnet --intnet3=LAN
stone@stone:~/CyberLab$ vboxmanage modifyvm myRouter --nic4=intnet --intnet4=DMZ
```

Finally, let's make sure everything stuck:

```bash
stone@stone:~/CyberLab$ vboxmanage showvminfo myRouter | grep NIC
NIC 1:                       MAC: 0800271C89EA, Attachment: NAT, Cable connected: on...
...
NIC 2:                       MAC: 0800278830D6, Attachment: Host-only Interface 'vboxnet0', Cable connected: on...
...
NIC 3:                       MAC: 08002771C9B8, Attachment: Internal Network 'LAN', Cable connected: on...
...
NIC 4:                       MAC: 08002737E929, Attachment: Internal Network 'DMZ', Cable connected: on...
...   
```

Nice. We've given ourselves four distinct network connections, each serving a different purpose. Our router now has a way to reach the internet, a private management connection, and two isolated internal networks to route traffic between.

Much better. Now we just need to teach this thing how to actually route. Fortunately, we can do that from inside the machine itself, so fire it back up and log in.

## Configuring the Router

Alright. Now that we've got our virtual hardware sorted out, it's time to give this thing a job.

We'll be configuring four things:

- **Netplan:** Assign IP addresses and configure our network interfaces.
- **Sysctl:** Enable IP forwarding so our router can actually route traffic.
- **nftables:** Establish firewall rules and configure network address translation.
- **dnsmasq:** Provide DHCP and DNS services to our internal networks.

Let's start with Netplan.

### Network Interfaces

First, let's see what we're working with. 

```bash
stone@myRouter:~$ ip -br link
lo	UNKNOWN		00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
enp0s3	UP		08:00:27:1c:89:ea	<BROADCAST,MULTICAST,UP,LOWER_UP>
enp0s8	UP		08:00:27:88:30:d6	<BROADCAST,MULTICAST,UP,LOWER_UP>
enp0s9	UP		08:00:27:71:c9:b8	<BROADCAST,MULTICAST,UP,LOWER_UP>
enp0s10	UP		08:00:27:37:e9:29	<BROADCAST,MULTICAST,UP,LOWER_UP>
```

Great. We can cross-reference their MAC addresses with the output of `vboxmanage showvminfo myRouter` on our host machine to identify which interface corresponds to each of our four VirtualBox adapters. Let's use that to create our Netplan configuration:

```bash
stone@myRouter:~$ sudo nano /etc/netplan/cyberlab.yaml
```

We'll use MAC address matching to assign consistent names to our interfaces. This makes it a bit more intuitive when thinking about which internal interface corresponds to which VirtualBox adapter. We'll just need to account for any changes to these MAC addresses when we eventually migrate our appliance into EVE-NG.

```yaml
network:
  version: 2
  ethernets:
    wan0:
      match:
        macaddress: "08:00:27:1c:89:ea"
      set-name: wan0
      dhcp4: true

    mgmt0:
      match:
        macaddress: "08:00:27:88:30:d6"
      set-name: mgmt0
      addresses:
        - 192.168.56.101/24

    lan0:
      match:
        macaddress: "08:00:27:71:c9:b8"
      set-name: lan0
      addresses:
        - 192.168.10.1/24

    dmz0:
      match:
        macaddress: "08:00:27:37:e9:29"
      set-name: dmz0
      addresses:
        - 192.168.20.1/24
```

A quick rundown:

- `wan0` uses DHCP to obtain an IP address from VirtualBox.
- `mgmt0` receives a static address on our host-only network.
- `lan0` and `dmz0` receive static addresses on their respective internal networks.

Our management network uses the 192.168.56.0/24 subnet, with the host occupying 192.168.56.1. I've assigned the router 192.168.56.101. The LAN and DMZ use 192.168.10.0/24 and 192.168.20.0/24, with the router occupying .1 on both.

I'm pretty happy with this configuration. Let's see how Netplan feels about it.

```bash
stone@myRouter:~$ sudo chmod 600 /etc/netplan/cyberlab.yaml
stone@myRouter:~$ sudo netplan generate
stone@myRouter:~$ sudo netplan try
```

If everything looks good, confirm the configuration when prompted. Then we can apply it and check our work

```bash
stone@myRouter:~$ sudo netplan apply
stone@myRouter:~$ ip -br addr
lo	UNKNOWN		127.0.0.1/8 ...
wan0	UP				10.0.2.15/24 ...
mgmt0  UP				192.168.56.101/24 ...
lan0	UP				192.168.10.1/24 ...
dmz0	UP				192.168.20.1/24 ...
```

Gorgeous. We've got all four interfaces with their assigned addresses. Now we just need to teach Linux what to do with them.

### IP Forwarding

Now Linux doesn't forward packets between network interfaces by default, and it would be crazy if it did. Fortunately, we can change this pretty easily by creating a single-line configuration file under `/etc/sysctl.d/`.

```bash
stone@myRouter:~$ sudo nano /etc/sysctl.d/cyberlab.conf
```

And add this line:

```ini
net.ipv4.ip_forward=1
```

This tells the Linux kernel to forward IPv4 packets between network interfaces rather than simply accepting packets addressed to itself. We've basically turned a residence into a post-office by hypnotically convincing the homeowner that the neighborly thing to do when he 'mistakenly' receives his neighbor's mail is to walk it over to the correct address every single time. This way, we can stuff his mailbox with anything that anyone wants delivered and he'll just do all the work without raising a fuss.

We can gloss right over the villainously exploitative implications of the analogy and just apply the configuration:

```bash
stone@myRouter:~$ sudo sysctl --system
...
stone@myRouter:~$ sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 1
```

Excellent. Our hypnotized homeowner is now compelled to route packets between networks forever. Mwahaha.

Of course, just because our mailman is willing to deliver *anything* doesn't mean we should let him deliver **everything**. Let's lay down the law with a fiery wall (yeah I got bars).

### Firewall & NAT

We'll be using `nftables` to manage our firewall rules. Let's get it installed.

```bash
stone@myRouter:~$ sudo apt update
...
stone@myRouter:~$ sudo apt install nftables
...
```

Before we start throwing rules at the wall, let's take a moment to think about what we actually want this firewall to accomplish.

Our router should:
- Allow established connections and related traffic.
- Accept SSH connections through our management interface.
- Allow LAN and DMZ clients to access DHCP and DNS services.
- Allow LAN and DMZ traffic to reach the WAN.
- Allow LAN clients to initiate connections into the DMZ.
- Prevent DMZ clients from initiating connections into the LAN.
- Restrict traffic originating from the router itself from leaving through the management interface.
- Translate internal addresses when traffic leaves through the WAN.

Let's put those rules into `/etc/nftables.conf`.

```bash
stone@myRouter:~$ sudo nano /etc/nftables.conf
```

Here's what we'll use:

```nft
#!/usr/sbin/nft -f

flush ruleset

table inet filter {
    chain input {
        type filter hook input priority 0;
        policy drop;

        iifname "lo" accept
        ct state established,related accept
        ip protocol icmp accept
        iifname "mgmt0" tcp dport 22 accept
        iifname { "lan0", "dmz0" } udp dport 67 accept
        iifname { "lan0", "dmz0" } udp dport 53 accept
        iifname { "lan0", "dmz0" } tcp dport 53 accept
    }

    chain forward {
        type filter hook forward priority 0;
        policy drop;

        ct state established,related accept
        iifname "lan0" oifname "wan0" accept
        iifname "dmz0" oifname "wan0" accept
        iifname "lan0" oifname "dmz0" accept
    }

    chain output {
        type filter hook output priority 0;
        policy accept;

        ct state established,related accept
        oifname "mgmt0" drop
    }
}

table ip nat {
    chain postrouting {
        type nat hook postrouting priority 100;
        policy accept;

        oifname "wan0" ip saddr { 192.168.10.0/24, 192.168.20.0/24 } masquerade
    }
}
```

There's a little more going on here, so let's break it down.

Our `input` chain governs traffic destined for the router itself. By setting its default policy to `drop`, we're denying anything that doesn't explicitly match one of our rules.

We're allowing SSH through `mgmt0`, so we can administer the router remotely. DHCP and DNS requests are also permitted through our LAN and DMZ interfaces.

Our `forward` chain handles traffic passing through the router. Notice that we're explicitly allowing connections from the LAN to the WAN, the DMZ to the WAN, and the LAN to the DMZ.

Everything else gets dropped by default.

This means our DMZ can access the internet and receive connections initiated from the LAN, but it can't independently initiate connections into the LAN. That's a little segmentation, courtesy of our friendly neighborhood firewall.

Finally, our `output` chain governs traffic originating from the router itself. We're allowing established and related traffic to continue, but dropping other traffic attempting to leave through `mgmt0`. This keeps our router from initiating arbitrary connections through the management interface.

And then there's NAT.

Our `postrouting` chain handles address translation for outgoing traffic. The `masquerade` rule replaces the source addresses of packets leaving through `wan0` with the address assigned to that interface. This allows multiple internal machines to share the same upstream connection.

We should double-check our syntax before moving on.

```bash
stone@myRouter:~$ sudo nft -c -f /etc/nftables.conf
```

No errors? Wonderful. Let's load the rules, enable the service, and inspect the active ruleset.

```bash
stone@myRouter:~$ sudo nft -f /etc/nftables.conf
stone@myRouter:~$ sudo systemctl enable --now nftables
...
stone@myRouter:~$ sudo nft list ruleset
...
```

If everything looks right, our firewall is officially in business. Huzzah.

### DHCP & DNS

Our router can now forward packets and decide which ones are allowed through. But our end-user machines still need a way to obtain network configurations and resolve domain names. Let's add `dnsmasq` to our grimoire.

```bash
stone@myRouter:~$ sudo apt install dnsmasq -y
...
```

Rather than cluttering the default configuration file, we'll just create our own. We're basically pros at this point anyway.

```bash
stone@myRouter:~$ sudo nano /etc/dnsmasq.d/cyberlab.conf
```

```ini
interface=lan0
interface=dmz0
bind-interfaces

no-resolv
server=1.1.1.1
server=8.8.8.8

dhcp-range=set:lan,192.168.10.100,192.168.10.199,255.255.255.0,12h
dhcp-option=tag:lan,option:router,192.168.10.1
dhcp-option=tag:lan,option:dns-server,192.168.10.1

dhcp-range=set:dmz,192.168.20.100,192.168.20.199,255.255.255.0,12h
dhcp-option=tag:dmz,option:router,192.168.20.1
dhcp-option=tag:dmz,option:dns-server,192.168.20.1

domain-needed
bogus-priv
```

Here's what's going on:

- We're binding dnsmasq to our LAN and DMZ interfaces, keeping those services off our WAN and management networks.
- For DNS resolution, dnsmasq will forward requests to Cloudflare (`1.1.1.1`) and Google (`8.8.8.8`). The `no-resolv` directive prevents it from using the system's resolver configuration instead.
- The two DHCP ranges provide each internal network with its own pool of addresses, along with the appropriate subnet mask, default gateway, and DNS server configuration.
- Finally, `domain-needed` and `bogus-priv` help prevent unnecessary forwarding of incomplete domain names and private reverse-DNS queries to our upstream DNS servers.

Let's check our syntax.

```bash
stone@myRouter:~$ sudo dnsmasq --test
dnsmasq: syntax check OK.
```

I'll take it. Let's enable the service, start it up, and check on the relevant sockets to make sure it's listening for those DNS and DHCP requests.

```bash
stone@myRouter:~$ sudo systemctl enable --now dnsmasq
...
stone@myRouter:~$ sudo systemctl status dnsmasq
...
stone@myRouter:~$ sudo ss -tulpn | grep dnsmasq
...
```

Fantastic. Things here are looking good, but all this talk about services listening for requests reminds me: We set our firewall rules up so that our host machine can establish connections to the router via SSH... but we haven't actually set up an SSH listener to receive those connection requests. Let's do that now before we forget.

### SSH

We probably should have done this sooner. Oh well, better late than never.

```bash
stone@myRouter:~$ sudo apt install openssh-server -y
...
```

Once it's finished installing, we can enable the service just like we did before, check the status, and peek at port 22 to make sure it's listening.

```bash
stone@myRouter:~$ sudo systemctl enable --now ssh
...
stone@myRouter:~$ sudo systemctl status ssh
...
stone@myRouter:~$ sudo ss -tlnp | grep ':22'
...
```

Beautiful. Our once listless Ubuntu server is now burdened with glorious purpose and armed with the ability to route and manage traffic between four distinct networks, distribute IP configurations and provide internet access to internal machines, and allow for remote administration from the host machine via SSH.

At least, that's the idea. Let's run some tests to make sure we've actually earned this sense of accomplishment.

## Testing the Router

We've configured our interfaces, enabled IP forwarding, established our firewall rules, and brought up DHCP and DNS. Time to find out if any of it works.

Let's power down our router and use `vboxmanage` to connect our end-user VMs to it. We'll use the Windows machine to test the LAN interface, and Kali to test our DMZ.

```bash
stone@stone:~/CyberLab$ vboxmanage modifyvm windows11 --nic1=intnet --intnet1=LAN
stone@stone:~/CyberLab$ vboxmanage modifyvm kali2026 --nic1=intnet --intnet1=DMZ
```

Good enough. Now let's boot all three machines up and get to testing.

```bash
stone@stone:~/CyberLab$ vboxmanage startvm myRouter
Waiting for VM "myRouter" to power on...
VM "myRouter" has been successfully started.
stone@stone:~/CyberLab$ vboxmanage startvm windows11
Waiting for VM "windows11" to power on...
VM "windows11" has been successfully started.
stone@stone:~/CyberLab$ vboxmanage startvm kali2026
Waiting for VM "kali2026" to power on...
VM "kali2026" has been successfully started.
```

Before we go any further, we'll need to let Windows respond to incoming ping requests, which the infamously over-protective Windows Defender Firewall won't allow by default. Let's open Command Prompt (as Administrator) and fix that.

```
C:\Windows\System32>netsh advfirewall firewall add rule name="Allow ICMPv4 Echo Request" protocol=icmpv4:8,any dir=in action=allow
Ok.

C:\Windows\System32>netsh advfirewall firewall show rule name="Allow ICMPv4 Echo Request"

Rule Name:                            Allow ICMPv4 Echo Request
----------------------------------------------------------------------
Enabled:                              Yes
Direction:                            In
Profiles:                             Domain,Private,Public
Grouping:
LocalIP:                              Any
RemoteIP:                             Any
Protocol:                             ICMPv4
                                      Type    Code
                                      8       Any
Edge traversal:                       No
Action:                               Allow
Ok.
```

And since we're already poking around in our windows machine, let's start our testing there. We can run `ipconfig` to see if we've been assigned an IP address from our router's dnsmasq service.

```
C:\Windows\System32>ipconfig

Windows IP Configuration

Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::8a3c:e883:1700:4d28%12
   IPv4 Address. . . . . . . . . . . : 192.168.10.187
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.10.1
```

Incredible. Our IPv4 address is within the 192.168.10.100-192.168.10.199 range we specified, and the default gateway correctly points to our router's LAN interface. Let's check for internet connectivity and DNS resolution next.

```
C:\Windows\System32>ping 1.1.1.1

Pinging 1.1.1.1 with 32 bytes of data:
Reply from 1.1.1.1: bytes=32 time=23ms TTL=126
Reply from 1.1.1.1: bytes=32 time=22ms TTL=126
Reply from 1.1.1.1: bytes=32 time=22ms TTL=126
Reply from 1.1.1.1: bytes=32 time=22ms TTL=126

Ping statistics for 1.1.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 22ms, Maximum = 23ms, Average = 22ms

C:\Windows\System32>nslookup google.com
Server:  UnKnown
Address:  192.168.10.1

Non-authoritative answer:
Name:    google.com
Addresses:  2607:f8b0:4006:81f::200e
          142.251.211.174
```

This is coming along surprisingly well. Let's see how our Kali machine is doing over on our DMZ interface.

```bash
┌──(kali㉿kali)-[~]
└─$ ip -br addr
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0             UP             192.168.20.181/24 fe80::a00:27ff:fe77:763f/64


┌──(kali㉿kali)-[~]
└─$ ping -c 4 1.1.1.1
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=62 time=22.5 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=62 time=22.1 ms
64 bytes from 1.1.1.1: icmp_seq=3 ttl=62 time=22.5 ms
64 bytes from 1.1.1.1: icmp_seq=4 ttl=62 time=21.9 ms

--- 1.1.1.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 21.910/22.276/22.540/0.264 ms

┌──(kali㉿kali)-[~]
└─$ nslookup google.com
Server:         192.168.20.1
Address:        192.168.20.1#53

Non-authoritative answer:
Name:   google.com
Address: 142.251.41.174
Name:   google.com
Address: 2607:f8b0:4006:81f::200e
```

So far, so good. Now let's make sure our host machine can successfully connect to the router via SSH.

```bash
stone@stone:~/CyberLab$ ssh stone@192.168.56.101
The authenticity of host '192.168.56.101 (192.168.56.101)' can't be established.
ED25519 key fingerprint is: SHA256:MqcsUpfUYJpho4Y7+PCQ184KYeZvO9syENh/zaNu2vM
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.56.101' (ED25519) to the list of known hosts.
stone@192.168.56.101's password: 
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-44-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sat Dec  5 10:40:37 PM UTC 2026

  System load:  0.0               Processes:             107
  Usage of /:   57.0% of 8.02GB   Users logged in:       0
  Memory usage: 16%               IPv4 address for wan0: 10.0.2.15
  Swap usage:   0%


Expanded Security Maintenance for Applications is not enabled.

53 updates can be applied immediately.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


stone@myRouter:~$ 
```

Awesome. Everything seems to be properly connected, and our DHCP, DNS, and SSH services are working as expected. Let's send a series of pings around the neighborhood to make sure traffic is being handled according to our firewall rules. Here's what we're looking for:

| Source           | Destination      | Expected Result |
| ---------------- | ---------------- | --------------- |
| Windows 11 (LAN) | Kali (DMZ)       | Succeed         |
| Windows 11 (LAN) | Router           | Succeed         |
| Windows 11 (LAN) | Host machine     | Fail            |
| Kali (DMZ)       | Windows 11 (LAN) | Fail            |
| Kali (DMZ)       | Router           | Succeed         |
| Kali (DMZ)       | Host machine     | Fail            |
| Router           | Windows 11 (LAN) | Succeed         |
| Router           | Kali (DMZ)       | Succeed         |
| Router           | Host machine     | Fail            |
| Host machine     | Router           | Succeed         |

Now, let's work our way through the list. From each machine, we'll use `ping` to test connectivity to the relevant destinations. Remember to use the appropriate interface addresses:

- Windows: `192.168.10.187`
- Kali: `192.168.20.181`
- Router (LAN): `192.168.10.1`
- Router (DMZ): `192.168.20.1`
- Router (Management): `192.168.56.101`
- Host: `192.168.56.1`

If everything behaves as expected, then we have a functioning router with basic network segmentation. Our LAN can communicate with the DMZ, both networks can access the internet, and neither can directly reach our host machine or bypass the firewall to access the management interface. Our router can also communicate with both internal networks, while its management interface remains restricted to connections initiated from the host.

Congratulations! We've successfully transformed a humble Ubuntu Server installation into a functional network router using nothing more than a handful of Linux networking tools. Not bad for a glorified mailbox.

In the next installment, we'll throw together a simple Layer 2 switch before introducing our modest collection of homebrewed network appliances to EVE-NG.

(But for real this time.)


<div align="center">
<img src=https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/VB%20NAT%20Infographic.png/>
</div>

## Project Overview

Designed, configured, and troubleshot a private virtual network using Oracle VirtualBox 7.1.4 to connect Kali Linux and a legacy Linux server.

The objective was to establish private VM-to-VM connectivity with outbound internet access while maintaining separation from direct inbound connections on the physical network.

The implementation required troubleshooting two related issues: an incorrect DHCP address pool and a VirtualBox NAT Network startup conflict.

## Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox 7.1.4 |
| Host OS | Windows |
| Guest VM 1 | Kali Linux |
| Guest VM 2 | Legacy Server (Linux) |
| Network mode | NAT Network |
| Network name | MakadaNatNet |
| Subnet | 10.11.12.0/24 |
| Gateway | 10.11.12.1 |
| DHCP server | 10.11.12.3 |
| DHCP pool | 10.11.12.4–10.11.12.254 |
| Kali assigned IP | 10.11.12.4 |

## Original Problem
**First problem: inconsistent configuration**
- 10.0.2.15 is commonly assigned by VirtualBox's standard NAT mode.
- 10.11.12.1 is the gateway for the newly configured NAT Network.
- The Kali machine appears to have retained an address associated with the old network while its routing information references the new network.
The likely causes are a stale DHCP lease, an old IP configuration, or changes to VirtualBox's adapter that have not fully taken effect.
<br><br>

**Kali Linux received IP address `10.0.2.15/24` despite being connected to a NAT Network configured with the `10.11.12.0/24` subnet.**
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/OVBNATConf.png" alt="App Screenshot" width="75%"/>
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/VMKaliNAT.png" alt="App Screenshot" width="75%"/>
</div>
<br><br>

**Its routing table showed a default gateway of `10.11.12.1`, creating an inconsistent network configuration.**
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/KaliCLI.png" alt="App Screenshot" width="75%"/> 
</div>
<br><br><br>

**Second problem: the NAT gateway was unreachable, preventing internet connectivity.**
- Running ip neigh showed the gateway IP in a FAILED state, indicating that Kali could not resolve the gateway's MAC address.
- Because the VirtualBox NAT gateway was unreachable, no traffic could pass between the VM and the internet.
- This suggested a problem with the VirtualBox NAT Network service or its configuration on the Windows host.
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/KaliCLIneigh.png" alt="App Screenshot" width="75%"/> 
</div>

## Investigation

### Phase 1: DHCP Addressing

Inspected Kali Linux using:
```bash
ip -4 addr show eth0
ip route
nmcli connection show --active
```
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/KaliCLInmcli.png" alt="App Screenshot" width="75%"/> 
</div>
<br>

```bash
nmcli -f ipv4.method,ipv4.addresses,ipv4.gateway connection show "Wired connection 1"
```
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/KaliCLInmclif.png" alt="App Screenshot" width="75%"/> 
</div>
The NetworkManager connection was configured for automatic IPv4 addressing.

The DHCP lease showed:

- DHCP server: `10.0.2.3`
- Client address: `10.0.2.15`
- Advertised gateway: `10.11.12.1`

Using VBoxManage on the Windows host, I found that the DHCP server was configured with a `10.0.2.x` address pool that didn't match the NAT Network subnet.
```powershell
& "C:\Program Files\Oracle|VirtualBox\VBoxManage.exe" natnetwork list
```
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/WindowsCLIBM.png" alt="App Screenshot" width="75%"/> 
</div>
<br>

```powershell
& "C:\Program Files\Oracle|VirtualBox\VBoxManage.exe" list dhcpservers
```
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/WindowsBMList.png" alt="App Screenshot" width="75%"/> 
</div>
<br><br>

### Phase 2: Gateway Connectivity

After correcting DHCP, Kali successfully received `10.11.12.4/24`, but internet connectivity continued to fail.

I tested the gateway:

```bash
ping -c 4 10.11.12.1
ip neigh show dev eth0
```
The neighbor table reported:

```text
10.11.12.1 FAILED
```
This indicated that Kali could not resolve the gateway's MAC address.

Verify the NAT process
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/WindowsCLIBMstop.png" alt="App Screenshot" width="75%"/> 
</div>

## Resolution

### Fix 1: Correct DHCP Configuration

Updated the DHCP server to use the intended subnet.

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" dhcpserver modify --network=MakadaNatNet --server-ip=10.11.12.3 --netmask=255.255.255.0 --lower-ip=10.11.12.4 --upper-ip=10.11.12.254 --enable
```
```text
NetworkName:     MakadaNatNet
Dhcpd IP:        10.11.12.3
LowerIPAddress:  10.11.12.4
UpperIPAddress:  10.11.12.254
NetworkMask:     255.255.255.0
Enabled:         Yes
```
Restart the DHCP server
```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" dhcpserver restart --network=MakadaNatNet
```
After reconnecting the Kali network interface, DHCP assigned the correct IP address:

`10.11.12.4/24`

**Results:**
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/Kaliresults.png" alt="App Screenshot" width="75%"/> 
</div>

### Fix 2: Resolve the NAT Network Startup Conflict

Stopped the existing VirtualBox DHCP server process through VBoxManage:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" dhcpserver stop --network "MakadaNatNet"
```

Started the NAT Network:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" natnetwork start --netname "MakadaNatNet"
```

Verified running VirtualBox networking processes:

```powershell
Get-Process -Name VBoxNetNAT,VBoxNetDHCP -ErrorAction SilentlyContinue
```
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/WindowsCLI.png" alt="App Screenshot" width="75%"/> 
</div>
The NAT and DHCP processes were running following the corrective actions.
<br><br>

**Results:**
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/Windowsdhcpserverresults.png" alt="App Screenshot" width="75%"/> 
</div>

## Verification

### Test 1: IP Address Assignment

```bash
ip -4 addr show eth0
```

**Result: PASS**

Kali received `10.11.12.4/24`, within the intended private subnet.

### Test 2: Default Gateway Connectivity

```bash
ping -c 4 10.11.12.1
```

**Result: PASS**

- 4 packets transmitted
- 4 packets received
- 0% packet loss
- Average latency: 0.826 ms

### Test 3: External Internet Connectivity

```bash
ping -c 4 1.1.1.1
```

**Result: PASS**

- 4 packets transmitted
- 4 packets received
- 0% packet loss
- Average latency: 23.552 ms

### Test 4: DNS Resolution and External Connectivity

```bash
ping -c 4 google.com
```

**Result: PASS**

- Domain name successfully resolved
- 4 packets transmitted
- 4 packets received
- 0% packet loss
- Average latency: 30.272 ms

### Test 5: VM-to-VM Connectivity

```bash
ping -c 4 10.11.12.5
```

**Results: PASS**
- 4 packets transmitted
- 4 packets received
- 0% packet loss
- Average latency: 3.721

## Key Results

| Test | Result |
|---|---|
| DHCP addressing | PASS |
| NAT gateway | PASS |
| Internet connectivity | PASS |
| DNS resolution | PASS |
| VM-to-VM communication | PASS |

## Root Cause Analysis

Two configuration issues contributed to the network failure.

**Root Cause 1: DHCP Subnet Mismatch**

The DHCP server's address pool remained configured for `10.0.2.0/24` while the NAT Network used `10.11.12.0/24`.

This resulted in Kali receiving an address incompatible with its intended network.

**Root Cause 2: VirtualBox DHCP Service Conflict**

The NAT Network could not start because VirtualBox detected an already-running DHCP server.

Stopping the DHCP server through VBoxManage and starting the NAT Network resolved the service conflict.

## Security Considerations

- Implemented a dedicated RFC 1918 private subnet.
- Used NAT Network instead of Bridged Networking to limit direct inbound access from the physical network.
- Configured DHCP for centralized private address allocation.
- Avoided unnecessary inbound port-forwarding rules.
- Kept the virtual lab separate from direct physical-LAN exposure.

NAT networking does not provide complete isolation. Additional firewall and egress controls would be necessary for a more restrictive environment.

## Skills Demonstrated

- Virtual network design and implementation
- Linux network troubleshooting
- TCP/IP addressing and subnetting
- DHCP server administration
- Routing and gateway analysis
- ARP/neighbor-resolution troubleshooting
- Oracle VirtualBox and VBoxManage
- Windows PowerShell
- Service conflict investigation
- Root-cause analysis and technical documentation

## Key Takeaways

This lab demonstrated the importance of troubleshooting networking problems across multiple layers.

An initially incorrect IP address was traced to the VirtualBox DHCP server rather than a manually configured Kali Linux address.

Correcting DHCP revealed a separate NAT service failure, requiring further investigation of gateway connectivity, process status, and service startup errors.

Using a systematic troubleshooting approach enabled the identification and resolution of both problems, restoring private network addressing, gateway connectivity, DNS resolution, and outbound internet access.

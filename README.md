<!-- ____________________________________________________________________________________________________________________BANNER___________________________________________________________________________________________________________________ -->
<div align="center">
<img src=https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/VB%20NAT%20Infographic.png/>
</div>

**A hands-on Linux networking case study: DHCP, NAT, gateway connectivity, and root-cause analysis**

<!-- ________________________________________________________________________________________________________________________________PROEJECT OVERVIEW_______________________________________________________________________________________________________ -->

## Executive Summary

I designed and configured a private **VirtualBox NAT Network** connecting **Kali Linux** and a **Legacy Linux Server**. The goal was to allow the virtual machines to communicate on a dedicated subnet while retaining outbound internet access for updates and security tools.

<br>

During implementation, I identified and resolved **two distinct failures**:
<br>
1. **DHCP subnet mismatch:** Kali received `10.0.2.15/24` even though the NAT Network was configured for `10.11.12.0/24`.
2. **NAT Network startup conflict:** After the DHCP address pool was corrected, Kali could not reach the virtual gateway because the NAT service was not successfully starting alongside an already-running DHCP server.

I investigated the problems using Linux IP and routing tools, NetworkManager, VBoxManage, and Windows PowerShell. After targeted corrections, **all five documented tests passed**, including Kali-to-Legacy-Server connectivity, with **0% packet loss**.

<!-- __________________________________________________________________________________________________________________________RESULTS AT A GLANCE_____________________________________________________________________________________________________________ -->

## Results at a Glance

| Test | Result |
|---|---|
| DHCP addressing | PASS |
| NAT gateway | PASS |
| Internet connectivity | PASS |
| DNS resolution | PASS |
| VM-to-VM communication | PASS |

<!-- ___________________________________________________________________________________________________________________________ENVIRONMENT____________________________________________________________________________________________________________ -->

## Lab Architecture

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

    
<!-- __________________________________________________________________________________________________________________________INCIDENT #1_____________________________________________________________________________________________________________ -->

## Incident 1: DHCP Subnet Mismatch

**Symptom:**
Kali receives 10.0.2.15 instead of 10.11.12.x.
The Kali machine appears to have retained an address associated with the old network while its routing information references the new network.
The likely causes are a stale DHCP lease, an old IP configuration, or changes to VirtualBox's adapter that have not fully taken effect.
<br>

Kali Linux received IP address `10.0.2.15/24` despite being connected to a NAT Network configured with the `10.11.12.0/24` subnet.
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/OVBNATConf.png" alt="App Screenshot" width="75%"/>
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/VMKaliNAT.png" alt="App Screenshot" width="75%"/>
</div>
<br>

Its routing table showed a default gateway of `10.11.12.1`, creating an inconsistent network configuration.
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/KaliCLI.png" alt="App Screenshot" width="75%"/> 
</div>
<br>

### Investigation
I checked Kali's interface, routes, active NetworkManager connection, and DHCP lease:

```bash
ip -4 addr show eth0                   # Check the assigned IPv4 address
ip route                               # Inspect the default gateway and routes
nmcli connection show --active         # Find the active NetworkManager profile
nmcli -f ipv4.method,ipv4.addresses,ipv4.gateway connection show "Wired connection 1"
```

<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/KaliCLInmcli.png" alt="App Screenshot" width="75%"/> 
</div>
<br>

The connection was set to `ipv4.method: auto`, meaning it requested an address via DHCP rather than using a manually configured static address. The lease data identified:
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/KaliCLInmclif.png" alt="App Screenshot" width="75%"/> 
</div>
<br>

The DHCP lease showed:
- DHCP server: `10.0.2.3`
- Client address: `10.0.2.15`
- Advertised gateway: `10.11.12.1`
<br>

I then inspected the NAT Network and DHCP server from **Windows PowerShell**:
```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" natnetwork list
```
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/WindowsCLIBM.png" alt="App Screenshot" width="75%"/> 
</div>
<br>

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list dhcpservers
```
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/WindowsBMList.png" alt="App Screenshot" width="75%"/> 
</div>
<br><br>

**Root cause**: The host-side VirtualBox DHCP server was configured for the wrong subnet. The guest's DHCP client was operating automatically, but the DHCP service supplied an incompatible address.

### Correction

I updated the **existing** DHCP server to match the NAT Network:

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
I reactivated Kali's NetworkManager profile to request updated settings: `10.11.12.4/24`

**Results:**
Kali received 10.11.12.4/24 via DHCP. Addressing was now correct, but connectivity to the NAT gateway still failed. This led to a second separate investigation.
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/Kaliresults2.png" alt="App Screenshot" width="75%"/> 
</div>
<br><br>
<!-- _______________________________________________________________________________________________________________________________INCIDENT #2________________________________________________________________________________________________________ -->

## Incident 2: NAT service conflict
After DHCP was corrected, Kali had `10.11.12.4/24` and a route through `10.11.12.1`, but it still could not reach the gateway or the internet.

### Investigation
I tested the gateway:

Running ip neigh showed the gateway IP in a FAILED state, indicating that Kali could not resolve the gateway's MAC address.
```bash
ping -c 4 10.11.12.1
ip neigh show dev eth0
```
The neighbor table reported:

```text
10.11.12.1 FAILED
```
This indicated that Kali could not resolve the gateway's MAC address. 
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/KaliCLIneigh.png" alt="App Screenshot" width="75%"/> 
</div>
<br>

Verify the NAT process
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/WindowsCLIBMstop.png" alt="App Screenshot" width="75%"/> 
</div>

<br>

**Root cause:** VirtualBox reported an already-running DHCP server when the NAT Network was started. The resulting startup failure left the guest without a reachable virtual gateway. <br>

### Correction
I stopped the DHCP service associated with the NAT Network, then started the NAT Network:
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

<br>
<br>

**Results:**
PowerShell displayed running VBoxNetNAT and VBoxNetDHCP processes. Subsequent tests from Kali confirmed gateway reachability, external connectivity, and DNS resolution.
<div align="left">
<img src="https://github.com/makadanmiller/virtualbox-nat-network-troubleshooting/blob/main/Windowsdhcpserverresults.png" alt="App Screenshot" width="75%"/> 
</div> 

<!-- _____________________________________________________________________________________________________________________RESULTS__________________________________________________________________________________________________________________ -->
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

<!-- _______________________________________________________________________________________________________________ROOT CAUSE ANALYSIS________________________________________________________________________________________________________________________ -->

## Root Cause Analysis

Two configuration issues contributed to the network failure. <br>

**Root Cause 1: DHCP Subnet Mismatch**
The DHCP server's address pool remained configured for `10.0.2.0/24` while the NAT Network used `10.11.12.0/24`.
This resulted in Kali receiving an address incompatible with its intended network. <br>

**Root Cause 2: VirtualBox DHCP Service Conflict**
The NAT Network could not start because VirtualBox detected an already-running DHCP server.
Stopping the DHCP server through VBoxManage and starting the NAT Network resolved the service conflict.

<!-- _____________________________________________________________________________________________________________________SECURITY CONSIDERATION__________________________________________________________________________________________________________________ -->

## Security Considerations

- **Private addressing**: Both guests use addresses from an RFC 1918 subnet, 10.11.12.0/24.
- **Reduced direct exposure**: NAT Network was used rather than Bridged Networking, avoiding direct placement on the physical LAN.
- **No unnecessary inbound mapping**: The documented configuration did not require port forwarding.
- **Important limitation**: NAT Network is not an air-gapped environment. The VMs can communicate with each other and make outbound connections; more restrictive labs require firewall and egress controls.

<!-- ___________________________________________________________________________________________________________SKILLS DEMONSTRATED____________________________________________________________________________________________________________________________ -->

## Skills Demonstrated

`VirtualBox` · `Linux Networking` · `DHCP` · `IPv4/Subnetting` · `Routing` · `ARP/Neighbor Discovery` · `NetworkManager` · `Windows PowerShell` · `VBoxManage` · `Root-Cause Analysis` · `Technical Documentation`

<!-- _______________________________________________________________________________________________________________KEY TAKEAWAYS________________________________________________________________________________________________________________________ -->

## Conclusion
I corrected the DHCP address pool, resolved the VirtualBox NAT/DHCP service startup conflict, and restored gateway, internet, and DNS connectivity. The final lab also demonstrated successful communication from Kali Linux (`10.11.12.4`) to the Legacy Linux Server (`10.11.12.5`).

The project illustrates a reproducible troubleshooting workflow: **observe the symptom** → **inspect the evidence** → **identify the fault** → **apply a targeted correction** → **verify the result**.


<div align="center">

# VirtualBox NAT Network
### Configuration & Troubleshooting

**Linux Networking | Virtualization | Root-Cause Analysis**

</div>

---

## Project Overview

Designed and troubleshot a private NAT Network
in Oracle VirtualBox using Kali Linux and a
legacy Linux server.

### Key Results

| Test | Result |
|---|---|
| DHCP addressing | PASS |
| NAT gateway | PASS |
| Internet connectivity | PASS |
| DNS resolution | PASS |
| VM-to-VM communication | Pending verification |

## Network Architecture

## Original Problem

Kali Linux received `10.0.2.15/24` instead
of an address within `10.11.12.0/24`.

## Investigation

DHCP lease analysis revealed a mismatch
between the server's address pool and
the configured NAT Network subnet.

## Resolution

Corrected the DHCP pool and resolved a
VirtualBox NAT/DHCP service startup conflict.

## Verification

![Connectivity Tests](screenshots/09-connectivity-verification.png)

## Lessons Learned

Network issues inside a VM may originate
from the hypervisor's networking services,
not necessarily the guest operating system.


# VirtualBox NAT Network Configuration & Troubleshooting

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

Kali Linux received IP address `10.0.2.15/24` despite being connected to a NAT Network configured with the `10.11.12.0/24` subnet.

Its routing table showed a default gateway of `10.11.12.1`, creating an inconsistent network configuration.

Reconnecting the network interface did not correct the issue.

After correcting the DHCP configuration, a second problem occurred: the NAT gateway was unreachable, preventing internet connectivity.

## Investigation

### Phase 1: DHCP Addressing

Inspected Kali Linux using:

```bash
ip -4 addr show eth0
ip route
nmcli connection show --active
nmcli -f DHCP4 device show eth0
```

The NetworkManager connection was configured for automatic IPv4 addressing.

The DHCP lease showed:

- DHCP server: `10.0.2.3`
- Client address: `10.0.2.15`
- Advertised gateway: `10.11.12.1`

Using VBoxManage on the Windows host, I discovered that the DHCP server was configured with a `10.0.2.x` address pool that did not match the NAT Network subnet.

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

### Phase 3: VirtualBox Service Investigation

I inspected the NAT and DHCP services using Windows PowerShell and VBoxManage.

Attempting to start the NAT Network produced:

```text
Cannot start DHCP server because it is already running
VBOX_E_OBJECT_IN_USE (0x80bb000c)
Failed to start network
```

This revealed a separate VirtualBox service startup conflict.

## Resolution

### Fix 1: Correct DHCP Configuration

Updated the DHCP server to use the intended subnet.

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" dhcpserver modify --network=MakadaNatNet --server-ip=10.11.12.3 --netmask=255.255.255.0 --lower-ip=10.11.12.4 --upper-ip=10.11.12.254 --enable
```

After reconnecting the Kali network interface, DHCP assigned the correct IP address:

`10.11.12.4/24`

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

The NAT and DHCP processes were running following the corrective actions.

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

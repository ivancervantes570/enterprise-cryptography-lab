# Lab 00 — Virtual Infrastructure

## Objective

Deploy a virtualized laboratory environment for implementing
and evaluating cryptographic protocols and enterprise
security services.

## Environment

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE 9.1.1 |
| Virtualization | QEMU/KVM |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Server VM | VM 101 — cryptoserver |
| Client VM | VM 102 — cryptoclient |
| Server CPU | 2 vCPUs |
| Server Memory | 4 GiB |
| Server Storage | 32 GiB |
| Client CPU | 2 vCPUs |
| Client Memory | 2 GiB |
| Client Storage | 20 GiB |

## Network Architecture

The lab uses a dual-homed network architecture with
two separate virtual bridges.

| Bridge | Purpose | Subnet |
|---|---|---|
| vmbr0 | Internet access and administration | Home LAN |
| vmbr1 | Dedicated cryptographic lab network | 192.168.77.0/24 |

| Host | Lab Interface | Lab IP Address |
|---|---|---|
| cryptoserver | ens19 | 192.168.77.10/24 |
| cryptoclient | enp6s19 | 192.168.77.20/24 |
| Windows VM (planned) | TBD | 192.168.77.30/24 |

The lab bridge has no physical uplink. Both Ubuntu
VMs retain separate interfaces for internet access.

The lab interfaces use static IPv4 addresses and
do not have a configured default gateway.

## Implementation

- Deployed dedicated Ubuntu Server virtual machines.
- Configured virtual storage and networking.
- Updated operating systems and installed administration utilities.
- Verified CPU support for hardware AES instructions.
- Installed the QEMU Guest Agent.
- Created a baseline server snapshot.
- Configured a dedicated virtual network using vmbr1.
- Configured persistent static addressing using Netplan.

## Design Decisions

Dedicated virtual machines separate experimental services
from existing production workloads.

A separate virtual network provides a controlled environment
for testing security protocols.

Static IP addressing ensures consistent communication
between lab endpoints.

A baseline snapshot provides a recovery point before
implementing security services.

## Testing and Validation

### Hardware Cryptographic Support

Command:

    lscpu | grep -w aes

Result: AES CPU instruction support was detected.

![AES support](../screenshots/infrastructure/03-aes-support.png)

### Network Configuration

Commands:

    ip -4 -br a
    ip -4 route

Result: [Record the verified interface addresses and routes.]

![Server network validation](../screenshots/infrastructure/08-server-netplan-configuration-validation.png)

![Client network validation](../screenshots/infrastructure/11-client-network-validation.png)

### Connectivity Testing

| Test | Expected Result | Actual Result |
|---|---|---|
| Client to server ICMP | 0% packet loss | Pass - 0% packet loss |
| Server to client ICMP | 0% packet loss | Pass - 0% packet loss |
| Client route selection | enp6s19 | Pass - enp6s19 |

![Client connectivity](../screenshots/infrastructure/12-client-to-server-ping.png)

![Server connectivity](../screenshots/infrastructure/13-server-to-client-ping.png)

## Troubleshooting

The server and client used different Linux network interface
names due to differences in their virtual hardware topology.

The Netplan configuration was adjusted to reference the
interface name appropriate to each machine.

## Security Considerations

Although vmbr1 has no physical uplink, the virtual
machines are also connected to the home network.
Firewall policies and service configurations are necessary
to prevent unintended service exposure.

## Lessons Learned

- Linux network interface names can vary between systems.
- Persistent networking configuration differs from temporary
  runtime configuration.
- Network reachability must be verified before implementing
  higher-level security protocols.
- A dedicated network does not automatically guarantee
  complete system isolation.

## Configuration Files

- [Server Netplan](../configs/netplan/server/60-cryptolab.yaml)
- [Client Netplan](../configs/netplan/client/60-cryptolab.yaml)

# Lab 00 — Virtual Infrastructure

## Objective

Deploy a virtualized laboratory environment for implementing and testing cryptographic protocols and enterprise security services.

## Environment

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE 9.1.1 |
| Virtualization | QEMU/KVM |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Processor | 2 vCPUs |
| Memory | 4 GiB |
| Virtual Storage | 32 GiB |
| Hostname | cryptoserver |

## Implementation

- Created a dedicated Ubuntu Server virtual machine.
- Configured virtual storage and networking.
- Installed and updated the operating system.
- Verified CPU support for hardware-accelerated AES instructions.
- Installed the QEMU Guest Agent and administration utilities.
- Created a baseline VM snapshot.

## Design Decisions

A dedicated virtual machine separates experimental services from existing workloads. A baseline snapshot provides a recovery point before implementing security services.

## Testing and Validation

## Network Architecture

## Troubleshooting

## Lessons Learned

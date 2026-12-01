# x86 Server Hardware Platform Notes

## Scope

This page belongs to the System & Server portfolio and covers only the server-hardware considerations for running network appliances or software-based infrastructure services on x86 systems.

The associated RouterOS core NAT configuration and its routing, BGP, VLAN, NAT, firewall and policy analysis are documented in the [Network Engineering portfolio](https://github.com/thnayem/network-engineering-portfolio/tree/main/platforms/mikrotik/x86-core-nat).

## Platform class

The hardware platform category discussed for this work is a server-class x86 system, such as HP, Supermicro, Dell or a compatible PC/server platform.

The supplied RouterOS configuration export does not identify the exact manufacturer, model, CPU, RAM, NIC model, PCIe topology, storage devices, RAID layout, RouterOS license or installation method. No exact hardware specification is claimed here.

## Hardware assessment checklist

| Component | What to verify |
|---|---|
| CPU | Exact model, core/thread topology, clock behavior and per-core utilization under packet-processing load |
| Memory | Installed capacity, memory pressure and stability under expected connection tracking and routing table size |
| Network adapters | NIC chipset, supported driver, firmware, port speed, queue count and hardware offload capabilities |
| PCIe | Slot generation/width, lane allocation and whether NICs share a constrained bus |
| NUMA | NIC-to-CPU locality and interrupt/queue placement on multi-socket platforms |
| Power and cooling | Redundant PSU, airflow, thermal behavior and sustained-load stability |
| Storage | Boot media health and appropriate persistence/backup for platform configuration |
| Remote management | BMC/IPMI/iLO/iDRAC availability, access control and out-of-band recovery |
| Physical resilience | Rack mounting, cabling, link redundancy and spare-part availability |

## Performance validation

Do not infer forwarding capacity from CPU core count, memory size or NIC link speed alone. A realistic test should measure throughput, packets per second, latency, loss, CPU headroom, connection setup rate and behavior under link failure using representative traffic.

Record the exact server model and component inventory only when supported by physical inspection or a trusted hardware inventory. A configuration export is not hardware inventory.

## Separation of responsibilities

- **System & Server portfolio:** physical server platform, CPU/RAM/NIC/PCIe, power, cooling, firmware, out-of-band management and hardware health.
- **Network Engineering portfolio:** RouterOS configuration, VLANs, BGP, route policy, NAT, firewall, traffic classification and network verification.

This separation keeps the hardware documentation in the server portfolio and the router configuration in the network portfolio.

---

**Documentation note:** This page records hardware assessment considerations only. It does not claim unprovided hardware specifications or benchmark results.

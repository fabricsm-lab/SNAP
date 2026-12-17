# SNAP – ServiceNow Autoprovisioning Portal

> Status: concept. The design and the first stories are being prepared; nothing is built yet.

**SNAP** is a ServiceNow application where teams request and manage their datacenter
infrastructure themselves, through catalog items: virtual machines, Kubernetes and Docker
workloads, and even ServiceNow instances on premises. Every request is approved, executed,
tracked in the CMDB and priced.

## What we want to achieve

- **Infrastructure in minutes, not days**: a request in the portal is executed automatically,
  with no ticket passed from team to team.
- **One portal for every platform**: VMware vSphere, Hyper-V, OpenStack, KVM and VirtualBox,
  Kubernetes and Docker, behind the same catalog and the same rules.
- **Every resource known**: what was created is a CI in the CMDB, with its owner, service,
  environment and lease.
- **Costs visible before and after**: the estimated cost is shown in the request; the real
  cost is reported per team, project and service.
- **Governance by default**: approvals, quotas, leases and an audit of every operation.

## What it will offer

### Virtual machines

- New virtual machine: template, size, environment, network, disks, approval.
- Change: size, disks added or extended.
- Start, stop, restart; snapshots (create, revert, delete); decommission.
- *My resources*: the resources of a user, their state and the actions allowed.

### Containers

- Kubernetes: a namespace for a team or project; deployment of an application from a manifest
  or a Helm chart; scale, restart, rollback.
- Docker: containers on a Docker host, including Compose: run, stop, restart, remove.

### ServiceNow instances on premises

- The machines of the instance, the installation, the configuration after install and the
  handover to the requester; start, stop, decommission.

### FinOps

- A cost model: rates per resource (vCPU, memory, storage tier, licence, Kubernetes quota)
  and environment, valid by period.
- Showback and chargeback per owner, cost center, project and service; monthly reports.
- Budgets with alerts; approval required above a cost limit.
- Optimization: idle and oversized resources, rightsizing proposals, forgotten resources.

### Governance

- Approvals by environment and cost, quotas per team, leases with reminders and automatic
  decommission, audit of every operation.

## How it works

```
 Portal (catalog item)  →  SNAP request  →  CIF profile  →  Pontis  →  datacenter
        ↑                                                       │
        └──────────── state, progress, cost, CI in the CMDB ←───┘
```

- **SNAP** holds the catalog, the requests, the rules and the costs.
- **[CIF4SNOW](https://github.com/fabricsm-lab/CIF4SNOW)** carries each operation as an
  integration profile.
- **[Pontis](https://github.com/fabricsm-lab/Pontis)** runs it in the datacenter through its
  connectors (virtualization, Kubernetes, Docker, Ansible, Terraform, PowerShell) and returns
  the progress of long tasks and the cost data.

## Contributing

Read the [common rules of FabricSM Lab](https://github.com/fabricsm-lab#contributing) first. The
`CONTRIBUTING.md` of this repository will follow when the development starts.

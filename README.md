# Active Directory Project

I built this to gain hands on experience with Windows Server administration and Active Directory in a simulated small business environment. Everything runs on a Windows Server 2022 VM inside Proxmox on an isolated Production VLAN.

---

## Environment

| Component | Details |
|---|---|
| Hypervisor | Proxmox VE 9.1 |
| Network | Production VLAN (192.168.20.x) |
| Domain Controller | Windows Server 2022, WIN-DC01 (192.168.20.10) |
| Client VM | Windows 10/11, WIN-CLIENT01 (192.168.20.11) |
| Domain | corp.home.arpa |

---

## What's Covered

- [Windows Server Setup](windows-server-setup.md) — base OS configuration, Server Manager, RDP, roles and features
- [Active Directory](active-directory.md) — domain controller setup, OU structure, users, groups, service accounts
- [Group Policy](group-policy.md) — password policy, account lockout, desktop policy, audit policy, USB restrictions
- [Client VM Domain Join](client-vm-domain-join.md) — Windows client joined to domain, GPO verification, AD login
- [Hyper-V](hyper-v.md) — Hyper-V role, virtual switch, nested VM deployment
- [SQL Server](sql-server.md) — SQL Server Express, SSMS, sample database, queries, AD-integrated logins

---

## Network

This environment sits on the Production VLAN of a segmented homelab network. The full network infrastructure is documented in the [Homelab repo](https://github.com/Josh117s/Homelab).

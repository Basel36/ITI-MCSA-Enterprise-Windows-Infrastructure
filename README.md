# ITI-MCSA-Enterprise-Windows-Infrastructure

![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![VMware Workstation](https://img.shields.io/badge/VMware-Workstation-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-3_Domains-1D4ED8?style=for-the-badge)
![Infrastructure](https://img.shields.io/badge/Services-DNS_%7C_GPO_%7C_IIS_%7C_FTP_%7C_WDS_%7C_WSUS-0F766E?style=for-the-badge)

A multi-domain Windows Server 2022 lab built for the **ITI 9-Month Professional Training Program — Cloud Architecture / MCSA**. It models a fictional enterprise with headquarters and Alexandria and Ismailia branches, and brings directory, client policy, deployment, updates, and internal services together.

---

## Table of Contents

- [Project at a glance](#project-at-a-glance)
- [The real lab environment](#the-real-lab-environment)
- [End-to-end project workflow](#end-to-end-project-workflow)
- [Enterprise architecture](#enterprise-architecture)
- [Server and client inventory](#server-and-client-inventory)
- [Active Directory and DNS](#active-directory-and-dns)
- [Group Policy and identity controls](#group-policy-and-identity-controls)
- [Delegated administration](#delegated-administration)
- [Service overview](#service-overview)
- [Requirements traceability](#requirements-traceability)
- [Project team and source](#project-team-and-source)

---

## Project at a glance

This project models a fictional organization with a headquarters domain and Alexandria and Ismailia branch domains. It brings together the services an administrator would use to manage users, computers, security settings, operating-system deployment, updates, and internal web/file services.

| At a glance | Project details |
|---|---|
| Physical lab hosts | Five separate physical laptops |
| Virtualization | VMware Workstation |
| VMware guest networking | **Bridged** over a shared mobile-phone hotspot |
| Virtual machines | 12 total: 8 server VMs and 4 client VMs |
| IPv4 addressing | Static IPv4; all VMs share `10.135.173.0/24` |
| Server platform | Windows Server 2022 |
| Forest functional level | Windows Server 2016 |
| Domain functional level | Windows Server 2016 |
| Forest root | `ITI.LOCAL` |
| Branch domains | `ALEX.ITI.LOCAL` and `ISM.ITI.LOCAL` |
| Core services | AD DS, DNS, Group Policy, IIS/FTP, WDS, and WSUS |


## The real lab environment

### Physical-to-virtual layout

The lab was assembled from **five separate physical laptops**, not from one centralized hypervisor. Each host ran VMware Workstation, and the virtual machines used Bridged networking across the shared hotspot network.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DBEAFE","primaryTextColor":"#172554","primaryBorderColor":"#2563EB","lineColor":"#64748B","secondaryColor":"#E0F2FE","tertiaryColor":"#F1F5F9","fontFamily":"Segoe UI, Arial"}}}%%
flowchart TB
    PHONE["Mobile phone<br/>mobile-data hotspot"] --> WLAN["Shared wireless lab network<br/>10.135.173.0/24"]
    WLAN --> L1["Physical laptop 1<br/>VMware Workstation"]
    WLAN --> L2["Physical laptop 2<br/>VMware Workstation"]
    WLAN --> L3["Physical laptop 3<br/>VMware Workstation"]
    WLAN --> L4["Physical laptop 4<br/>VMware Workstation"]
    WLAN --> L5["Physical laptop 5<br/>VMware Workstation"]
    L1 -. "Bridged guest networking" .-> GUESTS["VM guest workloads<br/>8 server VMs · 4 client VMs"]
    L2 -. "Bridged guest networking" .-> GUESTS
    L3 -. "Bridged guest networking" .-> GUESTS
    L4 -. "Bridged guest networking" .-> GUESTS
    L5 -. "Bridged guest networking" .-> GUESTS
    classDef network fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
    classDef host fill:#F1F5F9,stroke:#64748B,color:#0F172A,stroke-width:2px;
    classDef guests fill:#E0F2FE,stroke:#0284C7,color:#082F49,stroke-width:2px;
    class PHONE,WLAN network;
    class L1,L2,L3,L4,L5 host;
    class GUESTS guests;
```

### Confirmed shared network configuration

| Setting | Confirmed value |
|---|---|
| Network | `10.135.173.0/24` |
| IP address range | `10.135.173.x` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.135.173.112` |
| IP assignment | Static IPv4 on each VM |
| VMware network mode | Bridged |

Each VM has its own individual static address.

### VMware networking: Bridged and NAT

The completed project used **Bridged networking**: guest VMs joined the same local network as their host laptops and shared the confirmed lab subnet. 

| Lab element | Documented setup |
|---|---|
| Host computers | Five physical laptops |
| Shared connectivity | Mobile-phone hotspot using mobile data |
| Hypervisor | VMware Workstation |
| Guest network mode | Bridged |
| Server guests | Eight: five domain controllers and three service servers |
| Client guests | Four |
| Total guests | Twelve |

## End-to-end project workflow

The phases below show how the lab components fit together, from physical connectivity to documentation.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DBEAFE","primaryTextColor":"#172554","primaryBorderColor":"#2563EB","lineColor":"#64748B","secondaryColor":"#EDE9FE","tertiaryColor":"#CCFBF1","fontFamily":"Segoe UI, Arial"}}}%%
flowchart LR
    A["01 · Connect the lab<br/>Five laptops · hotspot<br/>Bridged VM networking"] --> B["02 · Establish identity<br/>DC1 · ITI.LOCAL<br/>AD DS · DNS"]
    B --> C["03 · Extend the forest<br/>DC2 · DC3 RODC<br/>ALEX · ISM domains"]
    C --> D["04 · Shape access<br/>OUs · GPOs<br/>Delegation · logon rules"]
    D --> E["05 · Deliver services<br/>IIS / FTP · WDS<br/>WSUS"]
    E --> F["06 · Verify and document<br/>Directory · policy · DNS<br/>Deployment · updates"]
    classDef lab fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
    classDef identity fill:#EDE9FE,stroke:#7C3AED,color:#2E1065,stroke-width:2px;
    classDef controls fill:#CCFBF1,stroke:#0F766E,color:#042F2E,stroke-width:2px;
    classDef services fill:#E0F2FE,stroke:#0284C7,color:#082F49,stroke-width:2px;
    classDef verify fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px;
    class A lab;
    class B,C identity;
    class D controls;
    class E services;
    class F verify;
```

| Phase | Work | Useful checkpoint |
|---|---|---|
| 1. Lab foundation | Connect the physical laptops to the shared hotspot; attach VMware guests using Bridged networking | Confirm cross-host guest reachability |
| 2. Directory foundation | Create `ITI.LOCAL` on DC1; add DC2, DC3, and the two child domains | Inspect domain-controller discovery, DNS, and replication |
| 3. Identity governance | Create OUs and accounts; configure GPOs, sign-in limits, profiles, software deployment, and delegation | Test policies with the intended user and computer |
| 4. Shared services | Configure IIS/FTP, WDS, and WSUS | Resolve sites, boot a WDS client, and check WSUS reporting |
| 5. Evidence and handoff | Run checks and record observed results and known gaps | Document evidence without presenting lab settings as production-ready |

### Managed client service overview

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#E0F2FE","primaryTextColor":"#082F49","primaryBorderColor":"#0284C7","lineColor":"#64748B","fontFamily":"Segoe UI, Arial"}}}%%
sequenceDiagram
    autonumber
    participant PC as Managed client
    participant WDS as WDS
    participant AD as AD DS / DNS
    participant GPO as OU / Group Policy
    participant WSUS as WSUS
    participant IIS as IIS / FTP
    PC->>WDS: PXE boot can request Windows setup
    WDS-->>PC: Boot and installation images
    PC->>AD: Directory and DNS services
    AD-->>PC: Identity and name resolution
    AD->>GPO: Policy scope for user and computer
    GPO-->>PC: Restrictions, profile settings, or assigned software
    PC->>WSUS: Report update status
    WSUS-->>PC: Approved updates
    PC->>IIS: Browse an internal website
    PC->>IIS: Use FTP with the configured account
```

This sequence is a conceptual overview of services available to managed clients

## Enterprise architecture

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DBEAFE","primaryTextColor":"#172554","primaryBorderColor":"#2563EB","lineColor":"#64748B","secondaryColor":"#EDE9FE","tertiaryColor":"#CCFBF1","fontFamily":"Segoe UI, Arial"}}}%%
flowchart TB
    subgraph ROOT["Forest root · ITI.LOCAL · Windows Server 2016 functional levels"]
        DC1["DC1 · Primary writable DC<br/>AD DS · DNS · Global Catalog · GPO"]
        DC2["DC2 · Additional writable DC<br/>Directory replication"]
        DC3["DC3 · Read-only DC<br/>DNS · Global Catalog · Password Replication Policy"]
        OUS["Department OUs<br/>Users · computers · policy scope"]
        DC1 <-->|"AD replication"| DC2
        DC1 -->|"RODC replication"| DC3
        OUS -. "GPO targeting" .-> DC1
    end
    subgraph BRANCH["Child domains · same forest"]
        DC4["DC4 · ALEX.ITI.LOCAL"]
        DC5["DC5 · ISM.ITI.LOCAL"]
    end
    DC1 <-->|"Parent-child trust"| DC4
    DC1 <-->|"Parent-child trust"| DC5
    subgraph SHARED["Shared infrastructure"]
        WEB["IIS web and FTP<br/>web1 · web2"]
        WDS["WDS<br/>PXE · Windows images"]
        WSUS["WSUS<br/>Synchronization · approvals"]
    end
    subgraph CLIENTS["Four client VMs"]
        PC1["PC1 · root-domain scenario"]
        PC3["PC3 · RODC scenario"]
        PC4["PC4 · ALEX.ITI.LOCAL"]
        WDSC["WDS test client<br/>fourth client VM · hostname not specified"]
    end
    DC1 -. "Directory and DNS" .-> PC1
    DC3 -. "RODC sign-in scenario" .-> PC3
    DC4 -. "Alexandria domain" .-> PC4
    WDS -->|"PXE network deployment"| WDSC
    WSUS <-->|"Update management"| CLIENTS
    WEB <-->|"Web and FTP access"| PC1
    WEB <-->|"Web and FTP access"| PC4
    classDef root fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
    classDef branch fill:#EDE9FE,stroke:#7C3AED,color:#2E1065,stroke-width:2px;
    classDef shared fill:#E0F2FE,stroke:#0284C7,color:#082F49,stroke-width:2px;
    classDef client fill:#F1F5F9,stroke:#64748B,color:#0F172A,stroke-width:2px;
    class DC1,DC2,DC3,OUS root;
    class DC4,DC5 branch;
    class WEB,WDS,WSUS shared;
    class PC1,PC3,PC4,WDSC client;
```

## Server and client inventory

### Eight server VMs

| System | Domain / placement | Responsibility documented in the report |
|---|---|---|
| **DC1** | `ITI.LOCAL` | Primary writable DC; creates the forest; DNS, Global Catalog, and Group Policy; NIC Teaming is documented with three active adapters |
| **DC2** | `ITI.LOCAL` | Additional writable DC; replicates from DC1 |
| **DC3** | `ITI.LOCAL` | Read-only DC; DNS and Global Catalog; Password Replication Policy controls credential caching |
| **DC4** | `ALEX.ITI.LOCAL` | Domain controller for the Alexandria child domain |
| **DC5** | `ISM.ITI.LOCAL` | Domain controller for the Ismailia child domain |
| **Web / FTP server** | ITI.LOCAL | IIS sites `web1` and `web2`; IIS FTP site |
| **WDS server** | ITI.LOCAL| Boot and installation images; PXE-based Windows setup |
| **WSUS server** | ITI.LOCAL | Update synchronization, approvals, and client reporting |


### Four client VMs

| Client | Domain / scenario | Description |
|---|---|---|
| **PC1** | ITI.LOCAL | Account sign-in restrictions, remote-access scenario, and cross-domain sign-in |
| **PC3** | ITI.LOCAL | `user9` signs in using credentials cached on DC3 |
| **PC4** | `ALEX.ITI.LOCAL` | `user7` is a local account; web-server administration, FTP backup, and browsing `web1` |
| **WDS test client** | Fourth client VM | Unnamed client used to boot through PXE and start Windows Setup from WDS. |


## Active Directory and DNS

DC1 creates the `ITI.LOCAL` forest root and hosts DNS and the Global Catalog. DC2 provides a second writable copy of the root-domain directory, while DC3 is a Read-Only Domain Controller that replicates from DC1 and applies a Password Replication Policy. DC4 and DC5 are the first domain controllers for `ALEX.ITI.LOCAL` and `ISM.ITI.LOCAL`.

| Domain controller | Role |
|---|---|
| DC1 | Primary writable DC for `ITI.LOCAL` |
| DC2 | Additional writable DC for `ITI.LOCAL` |
| DC3 | RODC for `ITI.LOCAL` |
| DC4 | DC for `ALEX.ITI.LOCAL` |
| DC5 | DC for `ISM.ITI.LOCAL` |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DBEAFE","primaryTextColor":"#172554","primaryBorderColor":"#2563EB","lineColor":"#64748B","secondaryColor":"#EDE9FE","fontFamily":"Segoe UI, Arial"}}}%%
flowchart TB
    ROOT["ITI.LOCAL forest root<br/>DC1 · DC2 · DC3 (RODC)"]
    ALEX["ALEX.ITI.LOCAL<br/>DC4"]
    ISM["ISM.ITI.LOCAL<br/>DC5"]
    ROOT <-->|"Parent-child trust"| ALEX
    ROOT <-->|"Parent-child trust"| ISM
    classDef root fill:#DBEAFE,stroke:#2563EB,color:#172554;
    classDef branch fill:#EDE9FE,stroke:#7C3AED,color:#2E1065;
    class ROOT root;
    class ALEX,ISM branch;
```

- DC1 hosts the `iti.local` DNS zone.
- Host (A) records exist for servers and computers.
- The report uses `www.web1.com` as a client name-resolution check.
- The ALEX domain controller hosts a secondary DNS zone for `web2`.
- `user6` in the ALEX domain uses that DNS setup to resolve `web2`.
- A secondary DNS zone is a read-only copy of a zone held by a primary DNS server.

### Organizational Units

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DBEAFE","primaryTextColor":"#172554","primaryBorderColor":"#2563EB","lineColor":"#64748B","secondaryColor":"#CCFBF1","tertiaryColor":"#F1F5F9","fontFamily":"Segoe UI, Arial"}}}%%
flowchart LR
    ROOT["ITI.LOCAL"] --> IT["IT OU"]
    ROOT --> HR["HR OU"]
    IT --> ITG["IT users and computers"]
    HR --> HRG["HR users and computers"]
    ITG -. "Linked policies" .-> GPIT["IT Group Policy"]
    HRG -. "Linked policies" .-> GPHR["HR / restricted-users policy"]
    classDef root fill:#DBEAFE,stroke:#2563EB,color:#172554;
    classDef ou fill:#CCFBF1,stroke:#0F766E,color:#042F2E;
    classDef policy fill:#EDE9FE,stroke:#7C3AED,color:#2E1065;
    class ROOT root;
    class IT,HR,ITG,HRG ou;
    class GPIT,GPHR policy;
```

This OU diagram is conceptual: it illustrates the IT and HR OU structure and linked policy scope.

## Group Policy and identity controls

| Account / scenario | Requirement | Documented implementation |
|---|---|---|
| `user3` and `user4` | ITI wallpaper, Control Panel restrictions, removable-storage restrictions | GPO settings linked to the restricted users' OU |
| `user1` | Cannot sign in to PC1 on Fridays | Active Directory Logon Hours |
| Restricted account(s) | Sign-in limited to specific computer(s) | Active Directory Log On To restrictions |
| Roaming user | Profile follows the user between computers | Roaming profile path configured on the account |
| `user3` | WinRAR deployment through Group Policy | Assigned MSI package through Group Policy Software Installation |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DBEAFE","primaryTextColor":"#172554","primaryBorderColor":"#2563EB","lineColor":"#64748B","secondaryColor":"#EDE9FE","tertiaryColor":"#CCFBF1","fontFamily":"Segoe UI, Arial"}}}%%
flowchart LR
    DC["Domain controllers"] --> OU["User or computer OU"]
    OU --> GPO["Linked Group Policy Object"]
    GPO --> C["Target client"]
    GPO --> P["Wallpaper · Control Panel · removable storage"]
    GPO --> L["Logon hours and workstation restrictions"]
    GPO --> S["Assigned WinRAR MSI"]
    C -. "Policy refresh" .-> GPO
    classDef dc fill:#DBEAFE,stroke:#2563EB,color:#172554;
    classDef policy fill:#EDE9FE,stroke:#7C3AED,color:#2E1065;
    classDef result fill:#CCFBF1,stroke:#0F766E,color:#042F2E;
    class DC dc;
    class OU,GPO policy;
    class C,P,L,S result;
```

The WinRAR package was placed in a shared folder on DC1 and assigned as an MSI through Computer Configuration → Software Settings → Software Installation.

## Delegated administration

| Account / scenario | Permission | Boundary |
|---|---|---|
| `user2` | Standard domain-user access; sign in to PC1; Remote Desktop sign-in to DC1 | Not a Domain Admin and not automatically an administrator in the server session |
| `user8` | Sign in only to the RODC; limited RODC administration; may shut down the RODC | Cannot create users; not granted broad writable-domain administration |
| `user9` | Sign in to PC3 using credentials cached on DC3 | Access depends on the DC3 Password Replication Policy |

Remote Desktop sign-in permission grants a sign-in session only; it does not automatically grant administrative privileges. The RODC Password Replication Policy determines whether an account's credentials may be cached, while sensitive groups such as Administrators are denied caching.

## Service overview

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#E0F2FE","primaryTextColor":"#082F49","primaryBorderColor":"#0284C7","lineColor":"#64748B","secondaryColor":"#DBEAFE","tertiaryColor":"#DCFCE7","fontFamily":"Segoe UI, Arial"}}}%%
flowchart LR
    CLIENT["Domain clients"]
    DNS["DNS<br/>web1 / web2 names"]
    IIS["IIS<br/>web1 · web2"]
    FTP["IIS FTP<br/>FTP client (FileZilla)"]
    WDS["WDS<br/>PXE · boot/install images"]
    WSUS["WSUS<br/>sync · approvals"]
    CLIENT --> DNS --> IIS
    CLIENT <-->|"Content transfer"| FTP
    WDS -->|"Network OS setup"| CLIENT
    WSUS <-->|"Client reporting / approved updates"| CLIENT
    classDef client fill:#F1F5F9,stroke:#64748B,color:#0F172A,stroke-width:2px;
    classDef name fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
    classDef web fill:#CCFBF1,stroke:#0F766E,color:#042F2E,stroke-width:2px;
    classDef delivery fill:#E0F2FE,stroke:#0284C7,color:#082F49,stroke-width:2px;
    classDef updates fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px;
    class CLIENT client; class DNS name; class IIS,FTP web; class WDS delivery; class WSUS updates;
```
### IIS and FTP

The web / FTP server runs Internet Information Services (IIS) with `web1` and `web2`, plus an IIS FTP site.

- `web1` and `web2` are reached by DNS name.
- The report uses `www.web1.com` for a client name-resolution check.
- FileZilla is the FTP client application used to upload or transfer files.
- `user7` is a local account on PC4, not an Active Directory account.
- `user7` uses RDP to administer the web server, FTP to copy backups, and DNS to browse `web1`.
- `user6` in the ALEX domain uses the ALEX secondary DNS zone to resolve `web2`.
- The configured service is plain FTP, not encrypted FTPS.

The README security section documents this and other lab limitations: [Security, scope, and known limitations](#security-scope-and-known-limitations).

### WDS

Windows Deployment Services (WDS) provides boot and installation images for network-based Windows setup.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#E0F2FE","primaryTextColor":"#082F49","primaryBorderColor":"#0284C7","lineColor":"#64748B","secondaryColor":"#F1F5F9","fontFamily":"Segoe UI, Arial"}}}%%
sequenceDiagram
    participant PC as WDS test client
    participant Net as Lab network
    participant WDS as WDS server
    PC->>Net: Start PXE network boot
    Net->>WDS: Locate the WDS service
    WDS-->>PC: Provide boot image
    PC->>WDS: Request Windows installation
    WDS-->>PC: Provide installation image and setup
```

### WSUS

1. The WSUS server role is configured and synchronized with Microsoft Update as the upstream source.
2. The update catalog is synchronized.
3. Administrators approve updates for the target computer group.
4. A Group Policy Object configures **Specify intranet Microsoft update service location** for domain clients.
5. Clients report status to WSUS and receive approved updates.


## Requirements traceability

| Requirement | Corresponding solution | Validation focus |
|---|---|---|
| `user1` cannot sign in to PC1 on Fridays | Active Directory Logon Hours | Intended account and sign-in time |
| `user2` can sign in to PC1 and remotely access DC1 without Domain Admin rights | Remote Desktop sign-in permission with ordinary domain-user access | Session access and lack of administrative membership |
| `user3` receives WinRAR automatically | Assigned MSI through Group Policy Software Installation | Policy refresh and client installation |
| `user3` and `user4` receive wallpaper and restrictions | OU-linked GPO for wallpaper, Control Panel, and removable storage | Applied policy on the intended clients |
| `user8` receives limited RODC administration | RODC delegation and sign-in restriction | Limited rights and RODC-only sign-in |
| `user9` signs in to PC3 with a cached RODC password | DC3 Password Replication Policy | Credential caching and RODC sign-in |
| Roaming profile follows a user | Roaming profile configuration | Sign-out/sign-in behavior across computers |
| `user6` in ALEX signs in to PC1 and browses `web2` | Cross-domain trust and ALEX secondary DNS zone | Trust and name resolution |
| `user7`, local to PC4, administers the web server and browses `web1` | RDP, IIS/FTP, and DNS | Local account, FTP authorization, and web access |
| A new client or WDS test client installs Windows over the network | WDS boot and installation images with PXE | New-client boot and setup |
| Domain computers receive centralized updates | WSUS and Group Policy client configuration | Client reporting and approved updates |

## Security, scope, and known limitations

| Topic | Scope and limitation |
|---|---|
| Networking | The temporary mobile-hotspot lab used VMware Bridged VMs on `10.135.173.0/24`, with `255.255.255.0` and gateway `10.135.173.112`. The detailed per-VM IP inventory is not included. VMware NAT was not implemented. |
| Least privilege | `user2` has limited Remote Desktop sign-in; `user8` has limited RODC administration. Neither is described as a Domain Admin. |
| RODC credentials | Password Replication Policy controls cached credentials and denies sensitive groups. |
| FTP | The project uses plain FTP, not encrypted FTPS. FTP should be encrypted or replaced in a production environment. |
| WSUS | The report indicates HTTP-style WSUS communication. HTTPS should be considered for production use. |
| Lab network | The hotspot is temporary and no VLAN, segmentation, firewall, or threat-control design is documented. |
| Availability | Replication and redundant roles are educational; no production recovery or failover testing is claimed. |
| Evidence | Report screenshots and command listings describe the lab; Mermaid diagrams are explanatory and not independent test evidence. |


## Project team and source

**Project team**

- Basel Mongy
- Mohamed Hosni
- Samira Magdy Ali
- Shahd Mekaawy
- Sherif Mohamed

**Project documentation:** [`ITI_MCSA_Project .docx`](./ITI_MCSA_Project%20.docx)

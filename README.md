# Windows Server 2022 Domain Lab (MCSA practical)

The practical project of the MCSA Windows Server part of my SOC training program at IT Gate Academy. I built a small company network in a lab: one Windows Server 2022 domain, the departments inside it, and the services a junior system administrator is expected to run day to day.

## What I configured

- **Active Directory Domain Services** - a new forest and domain, `cairo.local`
- **Organizational Units** - one per department: HR, Marketing, Sales
- **Users and security groups** - accounts placed in their department OU and added to the matching group
- **Shared folders and home folders** - department shares with access given through the groups, not per user
- **Printers** - shared printers with per-department allowed printing hours
- **DNS** - the domain's DNS on the server, with forward and reverse zones for the lab network
- **DHCP** - a scope handing out addresses to the domain clients
- **Group Policy** - policies applied at the OU level so each department gets its own settings
- **WSUS** - installed and configured as an update role, but not connected to Microsoft Update in the lab

VLANs and switching were not part of this project - it was a Windows administration lab, not a network design one.

## Screenshots from the lab

Every image below is a screenshot taken from the lab itself, cropped to the window that shows the setting.

### Network settings

![Static IPv4 settings on the server adapter: 10.0.0.5, mask 255.0.0.0, preferred DNS 10.0.0.1](screenshots/ipv4-static.jpg)

### Active Directory

![Active Directory Users and Computers: the ALL OU holding HR, mark and sales, and the ALL security group](screenshots/aduc-ous.jpg)

### DNS

![DNS Manager: _msdcs.cairo.local, cairo.local, site1.com, site2.org and www.network.com, all running](screenshots/dns-zones.jpg)

### DHCP

![DHCP console: the IPv4 scope 10.0.0.0 Company-LAN, active on dc.cairo.local](screenshots/dhcp-scope.jpg)

### Group Policy

![Group Policy Management: the domain policies, and the per-department policy sets linked to HR, mark and sales](screenshots/gpo-linked.jpg)

### Shared folders

![Client signed in as sales1: AllUsers (H:), the private home folder (M:) and Departments (N:)](screenshots/shares-sales1.jpg)

### Printers

![Sharing tab: the queue shared as Sales-Printer](screenshots/printer-sharing.jpg)

![Advanced tab: available from 4:00 PM to 10:00 AM, priority 99](screenshots/printer-hours.jpg)

![Security tab: G_Sales holds Print permission on the Sales queue](screenshots/printer-permission.jpg)

### Additional roles

![File Server Resource Manager console on the server](screenshots/fsrm-console.jpg)

![Update Services console: WSUS installed, with no server connected yet](screenshots/wsus-console.jpg)

## Documentation

I documented the whole build as a 13-page report: cover page, contents, network topology, configuration tables, cropped screenshots of every step (Server Manager, ADUC, DNS, DHCP, GPO, WSUS), and a "what I learned" section.

## What I learned

- How OUs, groups and GPOs work together: set the policy once at the OU, and every user and computer in it gets it
- Why permissions are given to groups and not to individual accounts
- How DNS and DHCP fit under Active Directory, and what breaks when DNS is wrong
- That a domain controller is a role on a server, and every service after it depends on AD being healthy first

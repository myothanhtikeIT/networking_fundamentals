# IT Administrator Toolkit Reference

good tools for Windows administration, troubleshooting, network discovery, and infrastructure monitoring.

---

## Windows administration and troubleshooting

### Windows Admin Toolkit

- **Type:** Third-party Windows GUI utility
- **Platform:** Windows 10/11
- **What it is:** Provides a categorized GUI for common Windows diagnostics and maintenance commands. The project includes command descriptions, safety notes, command previews, and guarded execution.
- browse a command catalogue, understand what a command does, and run it from a GUI.
- **don'ts:** Do not bypass SmartScreen or organizational security controls just to run it. Check the release's published SHA-256 checksums if downloading a release archive.
- **Links:**
  - [GitHub repository](https://github.com/DimitrisLai/Windows-Admin-Toolkit)
  - [Releases](https://github.com/DimitrisLai/Windows-Admin-Toolkit/releases)

### Windows Admin Center (Microsoft)

- **Type:** Browser-based Windows Server management platform
- **Platform:** Windows Server and supported Windows management hosts
- **What it does:** Provides a web-based interface for managing servers and clusters. Depending on the installed experience and extensions, tools include events, certificates, devices, networking, registry, roles and features, storage, updates, DHCP, DNS, firewall, PowerShell, processes, services, and more.
- **Why explore it:** Useful for learning day-to-day Windows Server administration without relying exclusively on Remote Desktop and individual MMC consoles.
- **Important distinction:** Windows Admin Center is a server administration platform, not simply a collection of local troubleshooting scripts.
- **Links:**
  - [Microsoft overview](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/overview)
  - [Manage servers and available tools](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/use/manage-servers)

### 1.3 Microsoft Sysinternals Suite

- **Type:** Collection of Windows troubleshooting and diagnostic utilities
- **Platform:** Windows
- **What it does:** Offers specialist tools for investigating processes, startup programs, file and registry activity, TCP connections, memory, Windows internals, and remote administration.
- **Useful utilities to learn first:**
  - **Process Explorer:** Inspect processes, handles, DLLs, and process relationships.
  - **Process Monitor:** Observe file-system, Registry, and process/thread activity in real time.
  - **Autoruns:** Inspect programs and components configured to start automatically.
  - **TCPView:** View TCP/UDP endpoints and the processes that own them.
  - **RAMMap:** Investigate physical memory usage.
  - **PsExec:** Run processes remotely; use carefully and only where authorized.
  - **Sysmon:** Record detailed system activity for security monitoring when deployed and configured.
- **Why explore it:** These utilities are common references for deeper Windows troubleshooting and are worth knowing even if you do not use every tool regularly.
- **Links:**
  - [Official Sysinternals Suite download](https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite)
  - [Complete Sysinternals utilities catalog](https://learn.microsoft.com/en-us/sysinternals/downloads/)

---

## 2. PowerShell script collections

These projects are useful for studying how administrators package repeatable tasks into scripts. Review the code before running it, especially scripts that change security settings, accounts, firewall rules, files, or remote machines.

### 2.1 SysAdmin-PS-Toolkit

- **Type:** Community PowerShell script collection
- **Platform:** Windows 10/11 and Windows Server (check each script's requirements)
- **What it contains:** The repository describes a collection of scripts for diagnostics, reporting, security, maintenance, software management, and remote administration.
- **Examples:** System inventory, disk-space reporting, network diagnostics, event-log analysis, performance monitoring, firewall configuration, software inventory, and remote PowerShell execution.
- **Why explore it:** A practical source of examples for script organization, comment-based help, parameters, error handling, logging, and confirmation prompts.
- **Caution:** Some scripts make changes or perform remote actions. Pay attention to administrator requirements, preview modes, WinRM configuration, and explicit execution switches.
- **Link:** [GitHub repository](https://github.com/MahmoudNoureddine/SysAdmin-PS-Toolkit)

### 2.2 SCAR.DEV Windows Admin Toolkit

- **Type:** Small, read-only PowerShell diagnostic toolkit
- **Platform:** Windows
- **What it does:** The project describes five diagnostic tools available both as standalone PowerShell scripts and as functions in an optional module. It returns structured results that can be converted to JSON or CSV.
- **Examples:** System health snapshot, pending reboot check, disk-space check, event-log summary, and network check.
- **Why explore it:** Particularly useful for studying scripts that gather information without changing the machine, and for seeing how structured output can feed another application.
- **Caution:** This is a small, early-stage community project. Review the code and test it before relying on its results.
- **Link:** [GitHub repository](https://github.com/scardotdev/WindowsAdminToolkit)

### 2.3 WinTools

- **Type:** Searchable Windows utility catalog and PowerShell launcher
- **Platform:** Windows / PowerShell
- **What it does:** Provides a searchable catalog of utilities and a PowerShell menu for launching selected tools. Its approach can fetch and run scripts or applications on demand.
- **Why explore it:** Useful as an example of a searchable tool catalogue and launcher experience.
- **Caution:** The documented quick-start uses a download-and-execute pattern (`irm ... | iex`). Do not run remote code blindly. Inspect the script and its source first, and download tools only from sources you trust.
- **Links:**
  - [GitHub repository](https://github.com/poziel/wintools)
  - [Browse the catalog](https://wintools.poziel.dev/)

---

## 3. Network discovery and diagnostics

### 3.1 Angry IP Scanner

- **Type:** Lightweight network scanner
- **Platform:** Windows, Linux, and macOS
- **What it does:** Scans IP address ranges and can gather information such as reachability, hostnames, MAC addresses, and selected port information, depending on the scan method and local network conditions.
- **Why explore it:** A simple way to get an initial inventory of devices visible from a network segment.
- **Limitation:** A basic IP scan does not reliably reveal the complete physical topology or every device on other VLANs. MAC-address discovery is most useful on the local Layer 2 network.
- **Links:**
  - [Official download page](https://angryip.org/download/)
  - [Source code](https://github.com/angryip/ipscan)

### 3.2 LibreNMS

- **Type:** Self-hosted network monitoring platform
- **Platform:** Linux server (also deployable using supported container approaches)
- **What it does:** Discovers and monitors network devices, commonly using SNMP. It collects interface and device metrics, graphs traffic and performance, supports alerting, and can build network maps from discovered relationships.
- **Why explore it:** Useful for monitoring routers, switches, interfaces, traffic, and network-device health over time.
- **Good learning topics:** SNMP, device discovery, interface counters, traffic graphs, alert rules, and LLDP/CDP-based neighbor discovery.
- **Links:**
  - [Official website](https://www.librenms.org/)
  - [Documentation](https://docs.librenms.org/)
  - [GitHub repository](https://github.com/librenms/librenms)

### 3.3 Netdisco

- **Type:** Self-hosted network inventory and discovery platform
- **Platform:** Linux server
- **What it does:** Uses network-device information, including SNMP and neighbor-discovery information where available, to inventory devices and identify MAC addresses and the switch ports where devices are observed.
- **Why explore it:** Particularly useful when trying to answer questions such as, "Which switch port is this MAC address connected to?"
- **Good learning topics:** SNMP, MAC address tables, ARP information, switch-port discovery, and LLDP/CDP neighbor relationships.
- **Limitation:** It is not intended to replace a full performance-monitoring and alerting platform.
- **Links:**
  - [Official website](https://netdisco.org/)
  - [GitHub repository](https://github.com/netdisco/netdisco)

---

## 4. Infrastructure monitoring and alerting

### 4.1 Zabbix

- **Type:** Self-hosted infrastructure monitoring and alerting platform
- **Platform:** Linux-based server components; agents are available for Windows and Linux monitoring targets
- **What it does:** Collects metrics from servers, operating systems, network devices, and services. It stores historical data, draws graphs, evaluates trigger conditions, and sends notifications when problems are detected.
- **Core concepts:**
  - **Host:** The device, service, or monitored entity.
  - **Item:** A metric or value collected from a host.
  - **Trigger:** A condition that defines when collected data represents a problem.
  - **Action:** A response to an event, such as sending a notification or executing a configured operation.
  - **Template:** A reusable set of monitoring items, triggers, graphs, and discovery rules.
- **Examples:** Alert when a server's disk space is low, CPU load remains high, an agent stops reporting, a network interface goes down, or a monitored service becomes unavailable.
- **Why explore it:** Excellent for learning monitoring design, metrics, thresholds, historical graphs, alerting, and incident response.
- **Links:**
  - [Official website](https://www.zabbix.com/)
  - [Introduction and architecture](https://www.zabbix.com/documentation/current/en/manual/introduction)
  - [Trigger/problem detection](https://www.zabbix.com/documentation/current/en/manual/config/triggers)

---

## 5. Suggested exploration order

Avoid installing everything at once. Explore the local Windows tools first, then add network discovery and monitoring services to the lab when resources allow.

| Order | Tool | First thing to try |
|---:|---|---|
| 1 | Sysinternals Suite | Use Process Explorer, Autoruns, TCPView, and Process Monitor in a Windows VM. |
| 2 | Windows Admin Center | Connect to a Windows Server 2022 lab VM and inspect events, services, storage, networking, and firewall settings. |
| 3 | Windows Admin Toolkit | Inspect its command catalogue, previews, explanations, and source code. Test it in a Windows VM. |
| 4 | SysAdmin-PS-Toolkit | Read the network diagnostics, system inventory, disk-space, and event-log scripts before running them. |
| 5 | Angry IP Scanner | Scan only a lab subnet you own or are authorized to assess. |
| 6 | LibreNMS | Set up SNMP on a lab router or managed switch and monitor its interfaces. |
| 7 | Zabbix | Install an agent on Windows Server and Debian; create a disk-space or host-availability alert. |
| 8 | Netdisco | Explore MAC-address and switch-port discovery after SNMP and neighbor discovery are configured. |
| 9 | SCAR.DEV Windows Admin Toolkit | Inspect its read-only scripts and structured JSON/CSV output. |
| 10 | WinTools | Browse the catalog; inspect any launcher script before executing it. |

### A note about lab resources

A monitoring platform can use meaningful memory and storage, especially when collecting and retaining historical metrics. Given a host with limited RAM, begin with one monitoring platform at a time. You do not need LibreNMS, Zabbix, and Netdisco running simultaneously to learn their concepts.

---

## 6. How these tools relate to NetDesk

NetDesk is the proposed personal project: a unified IT command and troubleshooting workbench. These existing tools are references and potential integrations, not necessarily components that need to be copied or replaced.

| NetDesk idea | Existing tool to study |
|---|---|
| Categorized Windows command GUI | Windows Admin Toolkit |
| Windows server administration GUI | Windows Admin Center |
| Specialist Windows diagnostics | Sysinternals Suite |
| Reusable PowerShell scripts | SysAdmin-PS-Toolkit; SCAR.DEV Windows Admin Toolkit |
| Searchable utility launcher | WinTools |
| Basic device discovery | Angry IP Scanner |
| Network monitoring and topology | LibreNMS |
| MAC address and switch-port discovery | Netdisco |
| Infrastructure metrics and alerting | Zabbix |

A possible NetDesk direction:

1. **Network Mode:** Common network diagnostic actions such as ping, traceroute, DNS lookup, interface details, routes, ARP/neighbors, and port checks.
2. **Administration Mode:** System information, processes, services, event logs, storage, users, permissions, and system health.
3. **Command Library:** What a command does, when to use it, platform syntax, required privileges, risks, and example output.
4. **Troubleshooting Playbooks:** Guided procedures for incidents such as DNS failure, no internet access, slow logon, low disk space, or a stopped service.
5. **Platform Adapters:** Execute the appropriate native command or API for Windows, Linux, Cisco IOS, VyOS, and other supported platforms.

The useful design principle is **one user-facing action, with a platform-specific implementation**. For example, "Show Routing Table" could map to `route print` on Windows, `ip route` on Linux, or `show ip route` on Cisco IOS and VyOS.

NetDesk should begin with read-only diagnostics. Configuration-changing operations should be a separate feature with previews, explicit confirmation, least-privilege execution, logging, and recovery planning.

---

## 7. Safe-use checklist

Before running a script or administration utility:

- [ ] Confirm that the download came from the project's official site or repository.
- [ ] Read the README and inspect the script/source code, especially if it downloads or launches additional code.
- [ ] Understand whether the operation is read-only, changes configuration, or deletes/overwrites data.
- [ ] Check whether administrator privileges are required and avoid running elevated without a reason.
- [ ] Test unfamiliar tools in a disposable VM or snapshot before using them on a primary machine.
- [ ] Use only networks and devices you own or are explicitly authorized to assess.
- [ ] Review command arguments and target addresses before scanning or making remote changes.
- [ ] Keep logs and record what changed when using configuration or maintenance scripts.
- [ ] Avoid blind remote execution patterns such as `irm <URL> | iex`; download and inspect the script first.
- [ ] Back up important configurations before making changes to routers, switches, or servers.

**Reminder:** A tool is not a substitute for understanding its output. The goal is to learn what to investigate, choose the right tool, interpret the results, and make changes safely.

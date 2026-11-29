# IT Administrator Toolkit Reference

Collection of good tools for Windows administration, troubleshooting, network discovery, and infrastructure monitoring.
---
## Windows administration and troubleshooting
### Windows Admin Toolkit

- **Type:** 3rd party Windows GUI utility
- **Platform:** for Windows OS
- **What it is:** Provides a categorized GUI for common Windows diagnostics and maintenance commands. The project includes command descriptions, safety notes, command previews, and guarded execution.
- browse a command catalogue, understand what a command does, and run it from a GUI.
- **Link to download**
  - [GitHub repository](https://github.com/DimitrisLai/Windows-Admin-Toolkit)
-  **Docs & History**
  - [Releases](https://github.com/DimitrisLai/Windows-Admin-Toolkit/releases)

### Windows Admin Center (Microsoft)

- **Type:** Browser-based Windows Server management platform
- **Platform:** Windows Server and supported Windows management hosts
- **What it is:** Provides a web-based interface for managing servers and clusters. Depending on the installed experience and extensions, tools include events, certificates, devices, networking, registry, roles and features, storage, updates, DHCP, DNS, firewall, PowerShell, processes, services, and more.
- Useful for learning daily Windows Server administration without relying exclusively on Remote Desktop and individual MMC consoles.
- **distinction:** Windows Admin Center is a server administration platform, not simply a collection of local troubleshooting scripts.
- **Links**
  - [Microsoft overview](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/overview)
  - [Manage servers and available tools](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/use/manage-servers)

### Microsoft Sysinternals Suite

- **Type:** Collection of Windows troubleshooting and diagnostic utilities
- **Platform:** Windows
- **What is this:** Offers specialist tools for investigating processes, startup programs, file and registry activity, TCP connections, memory, Windows internals, and remote administration.
- **Useful utilities to learn first:**
  - **Process Explorer** Inspect processes, handles, DLLs, and process relationships.
  - **Process Monitor** Observe file-system, Registry, and process/thread activity in real time.
  - **Autoruns** Inspect programs and components configured to start automatically.
  - **TCPView** View TCP/UDP endpoints and the processes that own them.
  - **RAMMap** Investigate physical memory usage.
  - **PsExec** Run processes remotely; use carefully and only where authorized.
  - **Sysmon** Record detailed system activity for security monitoring when deployed and configured.
- useful for deeper Windows troubleshooting
- **Links**
  - [Official Sysinternals Suite download](https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite)
  - [Complete Sysinternals utilities catalog](https://learn.microsoft.com/en-us/sysinternals/downloads/)

---

## PowerShell script collections

### SysAdmin-PS-Toolkit

- **Type:** Community PowerShell script collection
- **Platform:** Windows 10/11 and Windows Server (check each script's requirements)
- **What it has:** The repository describes a collection of scripts for diagnostics, reporting, security, maintenance, software management, and remote administration.
- **examples:** System inventory, disk-space reporting, network diagnostics, event-log analysis, performance monitoring, firewall configuration, software inventory, and remote PowerShell execution.
- A practical source of examples for script organization, comment-based help, parameters, error handling, logging, and confirmation prompts.
- Some scripts make changes or perform remote actions. Need to pay attention to administrator requirements, preview modes, WinRM configuration, and explicit execution switches.
- **Link** [GitHub repository](https://github.com/MahmoudNoureddine/SysAdmin-PS-Toolkit)

### SCAR.DEV Windows Admin Toolkit

- **Type:** Small, read-only PowerShell diagnostic toolkit
- **Platform:** Windows
- **What is it:** The project describes five diagnostic tools available both as standalone PowerShell scripts and as functions in an optional module. It returns structured results that can be converted to JSON or CSV.
- **examples** System health snapshot, pending reboot check, disk-space check, event-log summary, and network check.
- Particularly useful for studying scripts that gather information without changing the machine, and for seeing how structured output can feed another application.
- This is a small, early-stage community project. Review the code and test it before relying on its results.
- **Link:** [GitHub repository](https://github.com/scardotdev/WindowsAdminToolkit)

### WinTools

- **Type:** Searchable Windows utility catalog and PowerShell launcher
- **Platform:** Windows / PowerShell
- **What it is:** Provides a searchable catalog of utilities and a PowerShell menu for launching selected tools. 
Its approach can fetch and run scripts or applications on demand.
- Useful as an example of a searchable tool catalogue and launcher experience.
- The documented quick-start uses a download-and-execute pattern (`irm ... | iex`). 
Do not run remote code blindly. 
inspect the script and its source first, and download tools only from sources.
- **Links:**
  - [GitHub repository](https://github.com/poziel/wintools)
  - [Browse the catalog](https://wintools.poziel.dev/)

---

## Network discovery and diagnostics

### Angry IP Scanner

- **Type:** Lightweight network scanner
- **Platform:** Windows, Linux, and macOS
- **What it is:** Scans IP address ranges and can gather information such as reachability, hostnames, MAC addresses, and selected port information, depending on the scan method and local network conditions.
- Simple way to get an initial inventory of devices visible from a network segment.
- **Limitation:** A basic IP scan does not reliably reveal the complete physical topology or every device on other VLANs. MAC-address discovery is most useful on the local Layer 2 network.
- **Links:**
  - [Official download page](https://angryip.org/download/)
  - [Source code](https://github.com/angryip/ipscan)

### LibreNMS

- **Type:** self-hosted network monitoring platform
- **Platform:** Linux server (also deployable using supported container approaches)
- **What is it:** Discovers and monitors network devices, commonly using SNMP. It collects interface and device metrics, graphs traffic and performance, supports alerting, and can build network maps from discovered relationships.
- Useful for monitoring routers, switches, interfaces, traffic, and network-device health over time.
- **learning topics:** SNMP, device discovery, interface counters, traffic graphs, alert rules, and LLDP/CDP-based neighbor discovery.
- **Links**
  - [Official website](https://www.librenms.org/)
  - [Documentation](https://docs.librenms.org/)
  - [GitHub repository](https://github.com/librenms/librenms)

### Netdisco

- **Type:** Self-hosted network inventory and discovery platform
- **Platform:** Linux server
- **What is it:** Uses network-device information, including SNMP and neighbor-discovery information where available, to inventory devices and identify MAC addresses and the switch ports where devices are observed.
- Useful when trying to discover Switch port and Mac address connected to
- **learning topics** SNMP, MAC address tables, ARP information, switch-port discovery, and LLDP/CDP neighbor relationships.
- **Limitation** It is not intended to replace a full performance-monitoring and alerting platforms.
- **links**
  - [Official website](https://netdisco.org/)
  - [GitHub repository](https://github.com/netdisco/netdisco)

---

## Infrastructure monitoring and alerting

### Zabbix

- **Type:** Self-hosted infrastructure monitoring and alerting platform
- **Platform:** Linux-based server components; agents are available for Windows and Linux monitoring targets
- **What it is:** Collects metrics from servers, operating systems, network devices, and services. It stores historical data, draws graphs, evaluates trigger conditions, and sends notifications when problems are detected.
- **Core concepts:**
  - **Host:** The device, service, or monitored entity.
  - **Item:** A metric or value collected from a host.
  - **Trigger:** A condition that defines when collected data represents a problem.
  - **Action:** A response to an event, such as sending a notification or executing a configured operation.
  - **Template:** A reusable set of monitoring items, triggers, graphs, and discovery rules.
- **Examples:** Alert when a server's disk space is low, CPU load remains high, an agent stops reporting, a network interface goes down, or a monitored service becomes unavailable.
- Excellent for learning monitoring design, metrics, thresholds, historical graphs, alerting, and incident response.
- **links**
  - [Official website](https://www.zabbix.com/)
  - [Introduction and architecture](https://www.zabbix.com/documentation/current/en/manual/introduction)
  - [Trigger/problem detection](https://www.zabbix.com/documentation/current/en/manual/config/triggers)


---
## Additional tools
- Grafana 
    - Grafana is a visual dashboard tool that turns raw system data into easy-to-read charts, graphs, and alerts, like a car dashboard, engine collects speed and fuel data, and the dashboard shows it to users clearly.
        - **clarification** - Zabbix is a complete monitoring system that collects and stores data, while Grafana is mainly a visualization tool that displays data collected by other systems. They overlap in showing graphs and sending alerts, which is why sometimes it's confusing, but in real world many teams often use both together. :)
- Uptime Kuma
    - Monitor whether websites, servers, and services are online.
- AdGuard Home
    - Network-wide DNS filtering and ad blocking.
- Nextcloud
    - file storage and collaboration platform, similar to a private cloud drive.
- Vaultwarden
    - A lightweight alternative server compatible with Bitwarden clients.
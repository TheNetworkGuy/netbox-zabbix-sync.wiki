# NetBox ↔ Zabbix Sync

NetBox ↔ Zabbix Sync is a synchronization script that keeps devices and virtual machines in **Zabbix** aligned with their source of truth in **NetBox**.

The script queries NetBox for devices and/or virtual machines and ensures corresponding hosts exist and are updated in Zabbix. It can create, update, and maintain host configuration based on structured data stored in NetBox.

---

## What This Script Does

- Syncs **Devices** from NetBox to Zabbix
- Syncs **Virtual Machines** from NetBox to Zabbix
- Creates hosts if they do not exist
- Updates existing hosts when data changes
- Applies host groups based on logic and configuration
- Uses API-based authentication for both platforms
- Supports Docker and native Python execution

---

## Requirements

To run this project, you need:

- A working **NetBox** instance
- A working **Zabbix** instance
- API access to both platforms
- A valid NetBox API token
- A valid Zabbix user or API token
- Python 3.9+ (if not using Docker)

---

## High-Level Architecture

1. The script connects to NetBox via API.
2. It retrieves devices and/or virtual machines.
3. It evaluates configuration rules.
4. It connects to Zabbix via API.
5. It creates or updates matching hosts in Zabbix.

NetBox remains the **source of truth**.

---

## Getting Started

If you just want to get it running quickly, head over to:

 **[Quick Start](Quick-Start)**

For detailed installation options, see:

- [Installation](Installation)
- [Configuration](Configuration)
- [NetBox Preparation](Netbox-preperations)

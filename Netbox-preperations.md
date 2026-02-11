# NetBox Preparation

This page describes all of the NetBox-specific configuration required before running the `netbox-zabbix-sync` script.  
It covers creating custom fields, assigning them to the proper object types, and optional enhancements to improve the sync experience.

---

## Custom Fields

The sync script depends on certain custom fields being present in NetBox. These fields allow the script to assign and track Zabbix host information on the corresponding NetBox objects. :contentReference[oaicite:0]{index=0}

### Required Custom Fields

Create the following custom fields in **NetBox → Customization → Custom Fields**:

#### `zabbix_hostid`

- **Type:** Integer  
- **Name:** `zabbix_hostid`  
- **Required:** No  
- **Default:** null  
- **Object:** `dcim > device`  

This field is used to store the Zabbix host ID on NetBox devices. While not strictly required for the initial sync, it allows the script to match NetBox devices with their corresponding Zabbix host and avoid duplicate creation on subsequent runs. :contentReference[oaicite:1]{index=1}

#### `zabbix_template`

- **Type:** Text  
- **Name:** `zabbix_template`  
- **Required:** No  
- **Default:** null  
- **Object:** `dcim > device_type`  

This field is used to specify the default Zabbix template for devices of a given type. If you use config context for templates instead, this field is optional. :contentReference[oaicite:2]{index=2}

---

## Assign Custom Fields to Objects

After creating the custom fields:

1. Ensure `zabbix_hostid` is assigned to **Device** objects.
2. Ensure `zabbix_template` is assigned to **Device Type** objects.
3. If you plan to sync **Virtual Machines**, also assign a `zabbix_id`-like custom field to **Virtual Machine** objects. :contentReference[oaicite:3]{index=3}

Assigning these fields makes them visible on the NetBox UI and accessible through the API, which the sync script uses to read and write values.

---

## Optional: Custom Links

To improve user experience, you can add custom links that redirect from a NetBox device to its corresponding Zabbix host details.

Example custom link:

- **Name:** zabbix_latestData  
- **Text:** Show host in Zabbix  
- **URL:**  

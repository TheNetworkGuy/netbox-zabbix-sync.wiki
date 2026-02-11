# NetBox Preparation
## Custom Fields

The sync script depends on certain custom fields being present in NetBox. These fields allow the script to assign and track Zabbix host information on the corresponding NetBox objects.

### Required Custom Fields

Create the following custom fields in **NetBox → Customization → Custom Fields**

#### `zabbix_hostid`

- **Type:** Integer  
- **Name:** `zabbix_hostid`  
- **Required:** No  
- **Default:** null  
- **Object:** `dcim > device`  

This field is used to store the Zabbix host ID on NetBox devices. While not strictly required for the initial sync, it allows the script to match NetBox devices with their corresponding Zabbix host and avoid duplicate creation on subsequent runs.

#### `zabbix_template`

- **Type:** Text  
- **Name:** `zabbix_template`  
- **Required:** No  
- **Default:** null  
- **Object:** `dcim > device_type`  

This field is used to specify the default Zabbix template for devices of a given type. If you use config context for templates instead, this field is optional.

---

#### VM's

After creating the custom fields:

If you plan to sync **Virtual Machines**, also assign the `zabbix_id` custom field to **Virtual Machine** objects.

---

## Optional: Custom Links

To improve user experience, you can add custom links that redirect from a NetBox device to its corresponding Zabbix host details. These links can contain some interesting Jinja2 logic which we can utilize. This means that the link will only be available on devices which are actually synced to Zabbix. Devices such as patch panels will not have a link, avoiding confusion in the GUI.

Example custom links:

- **Name:** zabbix_latestdata  
- **Text:** {% if object.cf["zabbix_hostid"] %}Show host in Zabbix{% endif %}
- **URL:**  http://myzabbixserver.local/zabbix.php?action=latest.view&hostids[]={{ object.cf["zabbix_hostid"] }}

- **Name:** zabbix_problem
- **Text:** {% if object.cf["zabbix_hostid"] %}Show problems in Zabbix{% endif %}
- **URL:**  http://myzabbixserver.local/zabbix.php?action=problem.view&filter_set=1&hostids%5B0%5D={{ object.cf["zabbix_hostid"] }}

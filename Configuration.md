# Config file

First time user? Copy the `config.py.example` file to `config.py`. This file is
used for modifying filters and setting variables such as custom field names.

```sh
cp config.py.example config.py
```

| Setting                            |    Category   |   Type  |  Default  |  Description  |
| -------------                      | ------------- | --------| --------- | ------------- |
| templates_config_context           | Template logic  | Boolean | False     |Use config context as template source instead of a custom field|
| templates_config_context_overrule  | Template logic | Boolean | False     |Use custom fields as template source. If a template is referenced in the config context then it will overwrite the custom field template|
| template_cf  | Custom fields  | String | zabbix_template     | Name of the Netbox custom field used for listing Zabbix template (under device types) |
| device_cf  | Custom fields  | String | zabbix_hostid     | Name of the Netbox custom field used to store the Zabbix HostID |
| clustering | device syncing | Boolean | False | Set the use of clustering devices |
|create_hostgroups| Hostgroups | Boolean | True | Creates missing hostgroups in Zabbix. Requires hostgroup permissions in Zabbix|
|create_journal|Journal|Boolean|False|Enables the script to create journals in Netbox that show basic operations|
|sync_vms|VM|Boolean|False|Enables the sync of VM's on top of devices|
|vm_hostgroup_format|VM|String|"cluster_type/cluster/role"|Set the hostgroup format for virtual machines.
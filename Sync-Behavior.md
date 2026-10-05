# Virtual machines
By default only devices are synced. However the script also supports Virtual Machine syncing.

In order to use VM syncing, make sure that the `zabbix_id` custom field is also
present on Virtual machine objects in NetBox.

Use the `config.py` file and set the `sync_vms` variable to `True`.

You can set the `vm_hostgroup_format` variable to a customizable value for VM
hostgroups. The default is `cluster_type/cluster/role`.

To enable filtering for VM's, check the `nb_vm_filter` variable out. It works
the same as with the device filter (see documentation under "Hostgroup layout").
Note that not all filtering capabilities and properties of devices are
applicable to VM's and vice-versa. Check the NetBox API documentation to see
which filtering options are available for each object type.

# Hostgroups

Setting the `create_hostgroups` variable to `False` requires manual hostgroup
creation for devices in a new category. I would recommend setting this variable
to `True` since leaving it on `False` results in a lot of manual work.

> [!NOTE]
> This does mean that the Zabbix user account which the script uses needs to have permissions to create hostgroups.

> [!WARNING]
> Currently hostgroup deletion is not implemented due to complexity and edge cases. 

The format can be set with the `hostgroup_format` variable for devices and
`vm_hostgroup_format` for devices.

Any nested parent hostgroups will also be created automatically. For instance
the region `Berlin` with parent region `Germany` will create the hostgroup
`Germany/Berlin`.

Make sure that the Zabbix user has proper permissions to create hosts. The
hostgroups are in a nested format. This means that proper permissions only need
to be applied to the site name hostgroup and cascaded to any child hostgroups.

## Layout

The default hostgroup layout is "site/manufacturer/role". You can change
this behaviour with the hostgroup_format variable. The following values can be
used:

**Both devices and virtual machines**

| name          | description                                                                          |
| ------------- | ------------------------------------------------------------------------------------ |
| role          | Role name of a device or VM                                                          |
| region        | The region name                                                                      |
| site          | Site name                                                                            |
| site_group    | Site group name                                                                      |
| tenant        | Tenant name                                                                          |
| tenant_group  | Tenant group name                                                                    |
| platform      | Software platform of a device or VM                                                  |
| custom fields | See the section "Layout -> Custom Fields" to use custom fields as hostgroup variable |

**Only for devices**

| name         | description              |
| ------------ | ------------------------ |
| location     | The device location name |
| manufacturer | Device manufacturer name |

**Only for VMs**

| name         | description     |
| ------------ | --------------- |
| cluster      | VM cluster name |
| cluster_type | VM cluster type |

You can specify the value sperated by a "/" like so:

```
hostgroup_format = "tenant/site/dev_location/role"
```

You can also provide a list of groups like so:

```
hostgroup_format = ["region/site_group/site", "role", "tenant_group/tenant"]
```

**Group traversal**

The default behaviour for `region` is to only use the directly assigned region
in the rendered hostgroup name. However, by setting `traverse_region` to `True`
in `config.py` the script will render a full region path of all parent regions
for the hostgroup name. `traverse_site_groups` controls the same behaviour for
site_groups.

**Custom fields**

You can use the value of custom fields for hostgroup generation. This allows
more freedom and even allows a full static mapping instead of a dynamic rendered
hostgroup name.

For instance a custom field with the name `mycustomfieldname` and type string
has the following values for 2 devices:

```
Device A has the value Train for custom field mycustomfieldname.
Device B has the value Bus for custom field mycustomfieldname.
Both devices are located in the site Paris.
```

With the hostgroup format `site/mycustomfieldname` the following hostgroups will
be generated:

```
Device A: Paris/Train
Device B: Paris/Bus
```

**Empty variables or hostgroups**

Should the content of a variable be empty, then the hostgroup position is
skipped.

For example, consider the following scenario with 2 devices, both the same
device type and site. One of them is linked to a tenant, the other one does not
have a relationship with a tenant.

- Role: PDU
- Site: HQ-AMS

```
hostgroup_format = "site/tenant/role"
```

When running the script like above, the following hostgroup (HG) will be
generated for both hosts:

- Device A with no relationship with a tenant: HQ-AMS/PDU
- Device B with a relationship to tenant "Fork Industries": HQ-AMS/Fork
  Industries/PDU

The same logic applies to custom fields being used in the HG format:

```
hostgroup_format = "site/mycustomfieldname"
```

For device A with the value "ABC123" in the custom field "mycustomfieldname" ->
HQ-AMS/ABC123 For a device which does not have a value in the custom field
"mycustomfieldname" -> HQ-AMS

Should there be a scenario where a custom field does not have a value under a
device, and the HG format only uses this single variable, then this will result
in an error:

```
hostgroup_format = "mycustomfieldname"

NetBox-Zabbix-sync - ERROR - ESXI1 has no reliable hostgroup. This is most likely due to the use of custom fields that are empty.
```

### Extended site properties

By default, NetBox will only return the following properties under the 'site' key for a device:

- site id
- (api) url
- display name
- name
- slug
- description

However, NetBox-Zabbix-Sync allows you to extend these site properties with the full site information
so you can use this data in inventory fields, tags and usermacros.

To enable this functionality, enable the following setting in your configuration file:

`extended_site_properties = True`

Keep in mind that enabling this option will increase the number of API calls to your NetBox instance, 
this might impact performance on large syncs.

# Zabbix host description
You can set the description of a host on multiple ways. We offer a couple of defaults but the user is free to change it to something for their own environment or even a different value for a specific Netbox object.

The first way of setting a description is by configuring the "description" string in the configuration.
1. "Static" (default) will resolve in a static string with no dynamic properties: "Host added by NetBox sync script.".
2. "Dynamic" will resolve 2 dynamic flags and will show the following output: "Host by owner {owner} added by NetBox sync script on {datetime}."
3. Custom: You can type any string in the description field and it will be used for the host description. You can use dynamic flags which are listed down below.
4. Config context: you can set a custom description on a per-object bases in Netbox. This will override the description value which is configured as global configuration.
```json
{
    "zabbix": {
        "description": "This is the host description"
    }
}
```

Currently the only flags which are supported are:
| Flag | Description | Example |
|------|-------------|---------|
| {owner} | Resolves to the owner attribute on a Netbox object. Only works for Netbox 4.5 and above | Sysadmins |
| {datetime}| Resolves to the current datetime that the Zabbix host has been created. Format can be adjusted by the description_dt_format option | 2026-02-01 14:00:00 |

# Device and VM status

By setting a status on a NetBox device or VM you determine how the host is added (or
updated) in Zabbix. There are, by default, 3 options:

- Delete the host from Zabbix (triggered by NetBox status "Decommissioning" and
  "Inventory")
- Create the host in Zabbix but with a disabled status (Trigger by "Offline",
  "Planned", "Staged" and "Failed")
- Create the host in Zabbix with an enabled status (For now only enabled with
  the "Active" status)

You can modify this behaviour by changing the following list variables in the
script:

- `zabbix_device_removal`
- `zabbix_device_disable`

# Zabbix Inventory

This script allows you to enable the inventory on managed Zabbix hosts and sync
NetBox device properties to the specified inventory fields. To map NetBox
information to NetBox inventory fields, set `inventory_sync` to `True`.

You can set the inventory mode to "disabled", "manual" or "automatic" with the
`inventory_mode` variable. See
[Zabbix Manual](https://www.zabbix.com/documentation/current/en/manual/config/hosts/inventory#building-inventory)
for more information about the modes.

Use the `device_inventory_map` variable to map which NetBox properties are used in
which Zabbix Inventory fields. For nested properties, you can use the '/'
seperator. For example, the following map will assign the custom field
'mycustomfield' to the 'alias' Zabbix inventory field:

For Virtual Machines, use `vm_inventory_map`.

```python
inventory_sync = True
inventory_mode = "manual"
device_inventory_map = {"custom_fields/mycustomfield/name": "alias"}
vm_inventory_map = {"custom_fields/mycustomfield/name": "alias"}
```

See `config.py.example` for an extensive example map. Any Zabbix Inventory fields
that are not included in the map will not be touched by the script, so you can
safely add manual values or use items to automatically add values to other
fields.

# Template source

You can either use a NetBox device type custom field or NetBox config context
for the Zabbix template information.

Using a custom field allows for only one template. You can assign multiple
templates to one host using the config context source. Should you make use of an
advanced templating structure with lots of nesting then i would recommend
sticking to the custom field.

You can change the behaviour in the config file. By default this setting is
false but you can set it to true to use config context:

```python
templates_config_context = True
```

After that make sure that for each host there is at least one template defined
in the config context in this format:

```json
{
    "zabbix": {
        "templates": [
            "TemplateA",
            "TemplateB",
            "TemplateC",
            "Template123"
        ]
    }
}
```

You can also opt for the default device type custom field behaviour but with the
added benefit of overwriting the template should a device in NetBox have a
device specific context defined. In this case the device specific context
template(s) will take priority over the device type custom field template.

```python
templates_config_context_overrule = True
```

# Tags

This script can sync host tags to your Zabbix hosts for use in filtering,
SLA calculations and event correlation.

Tags can be synced from the following sources:

1. NetBox device/vm tags
2. NetBox config context
3. NetBox fields

Syncing tags will override any tags that were set manually on the host,
making NetBox the single source-of-truth for managing tags.

To enable syncing, turn on `tag_sync` in the config file.
By default, this script will modify tag names and tag values to lowercase.
You can change this behavior by setting `tag_lower` to `False`.

```python
tag_sync = True
tag_lower = True
```

## Device tags

As NetBox doesn't follow the tag/value pattern for tags, we will need a tag
name set to register the netbox tags.

By default the tag name is "NetBox", but you can change this to whatever you want.
The value for the tag can be set to 'name', 'display', or 'slug', which refers to the
property of the NetBox tag object that will be used as the value in Zabbix.

```python
tag_name = 'NetBox'
tag_value = 'name'
```

## Config context

You can supply custom tags via config context by adding the following:

```json
{
    "zabbix": {
        "tags": [
            {
                "MyTagName": "MyTagValue"
            },
            {
                "environment": "production"
            }
        ],
    }
}
```

This will allow you to assign tags based on the config context rules.

## NetBox Field

NetBox field can also be used as input for tags, just like inventory and usermacros.
To enable syncing from fields, make sure to configure a `device_tag_map` and/or a `vm_tag_map`.

```python
device_tag_map = {"site/name": "site",
                  "rack/name": "rack",
                  "platform/name": "target"}

vm_tag_map = {"site/name": "site",
              "cluster/name": "cluster",
              "platform/name": "target"}
```

To turn off field syncing, set the maps to empty dictionaries:

```python
device_tag_map = {}
vm_tag_map = {}
```

# Usermacros

You can choose to use NetBox as a source for Host usermacros by 
enabling the following option in the configuration file:

```python
usermacro_sync = True
```

Please be advised that enabling this option will _clear_ any usermacros
manually set on the managed hosts and override them with the usermacros
from NetBox.

There are two NetBox sources that can be used to populate usermacros:

1. NetBox config context
2. NetBox fields

## Config context

By defining a dictionary `usermacros` within the `zabbix` key in 
config context, you can dynamically assign usermacro values based on 
anything that you can target based on 
[config contexts](https://netboxlabs.com/docs/netbox/en/stable/features/context-data/)
within NetBox.

Through this method, it is possible to define the following types of usermacros:

1. Text
2. Secret
3. Vault

The default macro type is text, if no `type` and `value` have been set.
It is also possible to create usermacros with
[context](https://www.zabbix.com/documentation/7.0/en/manual/config/macros/user_macros_context).

Examples:

```json
{
    "zabbix": {
        "usermacros": {
            "{$USER_MACRO}": "test value",
            "{$CONTEXT_MACRO:\"test\"}": "test value",
            "{$CONTEXT_REGEX_MACRO:regex:\".*\"}": "test value",
            "{$SECRET_MACRO}": {
                "type": "secret",
                "value": "PaSsPhRaSe"
            },
            "{$VAULT_MACRO}": {
                "type": "vault",
                "value": "secret/vmware:password"
            },
            "{$USER_MACRO2}": {
                "type": "text",
                "value": "another test value"
            }
        }
    }
}

```

Please be aware that secret usermacros are only synced _once_ by default.
This is the default behavior because Zabbix API won't return the value of 
secrets so the script cannot compare the values with those set in NetBox.

If you update a secret usermacro value, just remove the value from the host
in Zabbix and the new value will be synced during the next run.

Alternatively, you can set the following option in the config file:

```python
usermacro_sync = "full"
```

This will force a full usermacro sync on every run on hosts that have secret usermacros set.
That way, you will know for sure the secret values are always up to date.

Keep in mind that NetBox will show your secrets in plain text. 
If true secrecy is required, consider switching to
[vault](https://www.zabbix.com/documentation/current/en/manual/config/macros/secret_macros#vault-secret) 
usermacros.

## Netbox Fields

To use NetBox fields as a source for usermacros, you will need to set up usermacro maps
for devices and/or virtual machines in the configuration file.
This method only supports `text` type usermacros.

For example:

```python
usermacro_sync = True
device_usermacro_map = {"serial": "{$HW_SERIAL}",
                        "role/name": "{$DEV_ROLE}", 
                        "url": "{$NB_URL}",
                        "id": "{$NB_ID}"}
vm_usermacro_map = {"memory": "{$TOTAL_MEMORY}",
                    "role/name": "{$DEV_ROLE}", 
                    "url": "{$NB_URL}",
                    "id": "{$NB_ID}"}
```

# Permissions

## NetBox

Make sure that the NetBox user has proper permissions for device read and modify
(modify to set the Zabbix HostID custom field) operations. The user should also
have read-only access to the device types.

## Zabbix

Make sure that the Zabbix user has permissions to read hostgroups and proxy
servers. The user should have full rights on creating, modifying and deleting
hosts.

If you want to automatically create hostgroups then the create permission on
host-groups should also be applied.

# Zabbix proxy

## Config Context
You can set the proxy for a device using the `proxy` key in config context.

```json
{
    "zabbix": {
        "proxy": "yourawesomeproxy.local"
    }
}
```

It is now possible to specify proxy groups with the introduction of Proxy groups
in Zabbix 7. Specifying a group in the config context on older Zabbix releases
will have no impact and the script will ignore the statement.

```json
{
    "zabbix": {
        "proxy_group": "yourawesomeproxygroup.local"
    }
}
```

The script will prefer groups when specifying both a proxy and group. This is
done with the assumption that groups are more resilient and HA ready, making it
a more logical choice to use for proxy linkage. This also makes migrating from a
proxy to proxy group easier since the group take priority over the individual
proxy.

```json
{
    "zabbix": {
        "proxy": "yourawesomeproxy.local",
        "proxy_group": "yourawesomeproxygroup.local"
    }
}
```

In the example above the host will use the group on Zabbix 7. On Zabbix 6 and
below the host will use the proxy. Zabbix 7 will use the proxy value when
omitting the proxy_group value.

## Custom Field

Alternatively, you can use a custom field for assigning a device or VM to 
a Zabbix proxy or proxy group. The custom fields can be assigned to both 
Devices and VMs. 

You can also assign these custom fields to a site to allow all devices/VMs
in that site to be configured with the same proxy or proxy group.
In order for this to work, `extended_site_properties` needs to be enabled in
the configuration as well.

To use the custom fields for proxy configuration, configure one or both 
of the following settings in the configuration file with the actual names of your 
custom fields:

```python
proxy_cf = "zabbix_proxy"
proxy_group_cf = "zabbix_proxy_group"
```

As with config context proxy configuration, proxy group will take precedence over 
standalone proxy when configured. 
Proxy settings configured on the device or VM will in their turn take precedence 
over any site configuration.

If the custom fields have no value but the proxy or proxy group is configured in config context,
that setting will be used.

# Set Interface parameters within NetBox

When adding a new device or VM, you can set the type of the primary ip interface with custom context. 
By default, the following configuration is applied when no config context is
provided:

- SNMPv2
- UDP 161
- Bulk requests enabled
- SNMP community: {$SNMP_COMMUNITY}

Due to Zabbix limitations of changing interface type with a linked template,
changing the interface type from within NetBox is not supported and the script
will generate an error.

For example, when changing a SNMP interface to an Agent interface:

```
NetBox-Zabbix-sync - WARNING - Device: Interface OUT of sync.
NetBox-Zabbix-sync - ERROR - Device: changing interface type to 1 is not supported.
```

To configure the interface parameters you'll need to use custom context. Custom
context was used to make this script as customizable as possible for each
environment. For example, you could:

- Set the config context directly on a device
- Set the configcontext on a tag, which you would add to a device (for
  instance, SNMPv3)
- Set the config context on a device role
- Set the config context on a site or region

## Agent interface configuration example
Configures a default Zabbix agent interface on the host.

```json
{
    "zabbix": {
        "interface_port": 10050,
        "interface_type": "agent"
    }
}
```

## SNMPv2 interface configuration example
Configures a SNMPv2 interface on the host. See [API reference](https://www.zabbix.com/documentation/current/en/manual/api/reference/hostinterface/object#details) for details on the used values.

```json
{
    "zabbix": {
        "interface_port": 161,
        "interface_type": "snmp",
        "snmp": {
            "bulk": 1,
            "community": "SecretCommunity",
            "version": 2
        }
    }
}
```

## SNMPv3 interface configuration example
Configures a SNMPv3 interface on the host. See [API reference](https://www.zabbix.com/documentation/current/en/manual/api/reference/hostinterface/object#details) for details on the used values.

```json
{
    "zabbix": {
        "interface_port": 161,
        "interface_type": "snmp",
        "snmp": {
            "authpassphrase": "SecretAuth",
            "bulk": 1,
            "securitylevel": 1,
            "securityname": "MySecurityName",
            "version": 3
        }
    }
}
```

We would recommend using usermacros for sensitive data such as community strings
since the data in NetBox is plain-text.

> [!NOTE]
> Not all SNMP data is required for a working configuration.
> [The following parameters are allowed](https://www.zabbix.com/documentation/current/manual/api/reference/hostinterface/object#details_tag "The following parameters are allowed") but
> are not all required, depending on your environment.

## IPMI interface configuration example
> [!WARNING]
> This feature is currently in development and not yet available

Configures an IPMI interface on the host. See [API reference](https://www.zabbix.com/documentation/current/en/manual/api/reference/hostinterface/object#details) for details on the used values.

```json
{
    "zabbix": {
        "interface_port": 623,
        "interface_type": "ipmi",
        "ipmi": {
            "username": "{$IPMI.USERNAME}",
            "password": "{$IPMI.PASSWORD}",
            "authtype": "MD5",
            "privilege": "operator"
        }
    }
}
```

You can use usermacros for the username and password, this is more secure as you can use Zabbix global vault or secret macros.

Allowed authtypes:
- default
- none
- MD2
- MD5
- straight
- OEM
- RMCP+

Allowed privileges:
- callback
- user
- operator
- admin
- OEM

> [!NOTE]
> Only username and password are required for a working configuration.
> Authtype and privilege are optional parameters, depending on your environment and devices.

## Out-of-band interfaces
> [!WARNING]
> This feature is currently in development and not yet available

NetBox allows you to assign an [out-of-band IP address](https://netboxlabs.com/docs/netbox/models/dcim/device/#out-of-band-oob-ip-address) to devices (currently not supported on VMs).
If you'd like to sync these as additional Zabbix interfaces, you can now do so.
In order to do this, set `oob_sync` to `True` in your configuration file and create config context to setup your OOB interfaces:

```json
{
    "zabbix": {
        "oob_interface_port": 623,
        "oob_interface_type": "ipmi"
    }
}
```

Although you can any interface type as the OOB interface, the primary and OOB interfaces will need to be different types.
For example, you could use the following combinations on a device:

* primary: agent, oob: snmp
* primary: agent, oob: ipmi
* primary: snmp, oob: ipmi

Having interfaces of the same type is not supported and will result in an error during sync!

### Example setup
Here is an example of config context describing a primary interface with a Zabbix agent and a Out-Of-Band interface with IPMI:

```json
{
    "zabbix": {
        "interface_port": 10050,
        "interface_type": "agent"
        "oob_interface_port": 623,
        "oob_interface_type": "ipmi",
        "ipmi": {
            "username": "{$IPMI.USERNAME}",
            "password": "{$IPMI.PASSWORD}",
            "authtype": "MD5",
            "privilege": "operator"
        }
    }
}
```

## Syncing DNS names
> [!WARNING]
> This feature is currently in development and not yet available

If `extended_ips` is enabled in the configuration, we will sync the configured [DNS names](https://netboxlabs.com/docs/netbox/models/ipam/ipaddress/#dns-name) to the interfaces (works for both primary IP and OOB IP).
When you prefer to use DNS over the IP address in Zabbix, set `prefer_dns` to `True` in your configuration file. This will use the DNS name if available or fallback to IP if it is not.

## Advanced interface configuration
> [!WARNING]
> This feature is currently in development and not yet available

You can override the ip address or dns names for (OOB) interfaces from config context if needed.
This allow you to, for instance, set the IP and DNS for a Zabbix proxy to localhost:

```json
{
    "zabbix": {
        "proxy": "yourawesomeproxy.local",
        "interface_ip": "127.0.0.1:,
        "interface_dns": "localhost",
        "interface_port": 10050,
        "interface_type": "agent"
    }
}
```

This way, the proxy will contact the agent on it's localhost address.
For OOB interfaces, you can use `oob_interface_ip` and/or `oob_interface_dns` respectively.

When [[Jinja2|Experimental-Features#config-context-rendering]] rendering support (experimental) has been enabled for config context, you can use advanced logic to setup your interface IP/DNS configurations.

This even allows for monitoring devices or VMs without an IP address set, e.g. a device with a dynamic IP and dyndns.
As an example, for hosts that don't have a primary IP set you could use this config context to allow monitoring based on a rendered DNS name based on the VM name:

```json
{
    "zabbix": {
        "interface_dns": "{{ data['name'] | lower() }}.mydomain.com"
    }
}
```




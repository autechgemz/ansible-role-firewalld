# Ansible Role: firewalld

## Description

Manage firewalld - Dynamic Firewalld Manager service. This is a frontend for nftables or iptables that internally converts configurations defined in XML into the backend nftables or iptables.

## Requirements 

- Ansible 2.9+

## Dependencies

None

## OS Platforms

- AlmaLinux 8+
- RockyLinux 8+

## Role Variables 

### firewalld_debug: (bool)

Enable debug mode for verbose output.

```yaml
firewalld_debug: false
```

### firewalld_package_ensure: (string)

Package installation state (present, absent, latest).

```yaml
firewalld_package_ensure: 'present'
```

### firewalld_service_ensure: (string) 

Service running state (started, stopped).

```yaml
firewalld_service_ensure: 'started'
```

### firewalld_service_enable: (bool) 

Enable service on boot.

```yaml
firewalld_service_enable: true
```

### firewalld_sysconfig_options: (list)

List of command-line arguments for the firewalld daemon. These options are written to `/etc/sysconfig/firewalld` as `FIREWALLD_ARGS`.

```yaml
firewalld_sysconfig_options: []
```

### Management Flags (Important)

Controls which firewalld features are managed by this role. **All flags default to `true`.**

```yaml
firewalld_config_zones_manage: true                # Zone management
firewalld_config_services_manage: true             # Custom service management
firewalld_config_helpers_manage: true              # Helper management
firewalld_config_icmptypes_manage: true            # ICMP type management
firewalld_config_ipsets_manage: true               # IPSet management
firewalld_config_policies_manage: true             # Policy management
firewalld_config_lockdown_whitelist_manage: true   # Lockdown whitelist management
```

### firewalld_config_options: (dict)

Main configuration file (`/etc/firewalld/firewalld.conf`) global settings.

```yaml
firewalld_config_options:
  DefaultZone: public           # Default zone
  MinimalMark: 100              # Minimal mark value
  CleanupOnExit: yes            # Cleanup on exit
  Lockdown: no                  # Lockdown mode
  IPv6_rpfilter: yes            # IPv6 reverse path filter
  IndividualCalls: no           # Individual calls mode
  LogDenied: off                # Denied packet logging (off/all/unicast/broadcast/multicast)
  AutomaticHelpers: system      # Automatic helpers (system/yes/no)
  FirewallBackend: nftables     # Backend (nftables/iptables)
  FlushAllOnReload: yes         # Flush all on reload
  RFC3964_IPv4: yes             # RFC3964 IPv4 filtering
  AllowZoneDrifting: no         # Allow zone drifting
```

**LogDenied Options:**
- `off`: No logging (default)
- `all`: Log all denied packets
- `unicast`: Log unicast packets only
- `broadcast`: Log broadcast packets only
- `multicast`: Log multicast packets only

### firewalld_config_services: (list)

Custom service definitions for `/etc/firewalld/services/`.

```yaml
firewalld_config_services: [] 
```

### firewalld_config_zones: (list)

Zone configurations for `/etc/firewalld/zones/`.

```yaml
firewalld_config_zones:
  - name: public
    short: Public
    description: "For use in public areas. You do not trust the other computers on networks to not harm your computer. Only selected incoming connections are accepted."
    target: default
    services:
      - ssh
```

### firewalld_config_ipsets: (list) 

IPsets configurations for `/etc/firewalld/ipsets/`.

```yaml
firewalld_config_ipsets: []
```

### firewalld_config_policies: (list) 

Policies configurations for `/etc/firewalld/policies/`.

```yaml
firewalld_config_policies: []
```

### firewalld_config_helpers: (list) 

Helpers configurations for`/etc/firewalld/helpers/`.

```yaml
firewalld_config_helpers: []
```

### firewalld_config_icmptypes: (list) 

Icmptypes configurations for `/etc/firewalld/icmptypes/`.

```yaml
firewalld_config_icmptypes: []
```

### firewalld_config_lockdown_whitelist: (dict) 

Manage firewalld lockdown whitelist for `/etc/firewalld/lockdown-whitelist.xml`.

```yaml
firewalld_config_lockdown_whitelist:
  commands:
    - /usr/bin/python3 -Es /usr/bin/firewall-config
    - /usr/bin/firewall-cmd
  selinux:
    - system_u:system_r:NetworkManager_t:s0
  users:
    - { id: "0" }
    - { name: "root" }
```

## Example vars:


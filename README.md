# san_zoning - Ansible Role

**Automated FC SAN zoning: Dell OpenManage HBA discovery + PowerMax port group lookup + Cisco MDS zone configuration**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Ansible](https://img.shields.io/badge/Ansible-2.14%2B-blue.svg)](https://docs.ansible.com/)
[![PowerMax](https://img.shields.io/badge/PowerMax-10.3%2B-green.svg)](https://www.dell.com/en-us/storage/powermax)

**Author:** @rawstorage

---

## 📋 Table of Contents

- [Disclaimer](#-disclaimer)
- [Overview](#-overview)
- [Plan / Apply Workflow](#-plan--apply-workflow)
- [Naming Convention](#-naming-convention)
- [Requirements](#-requirements)
- [Role Variables](#-role-variables)
- [Usage](#-usage)
- [PowerMax API Details](#-powermax-api-details)
- [PowerMax Host Creation](#-powermax-host-creation)
- [MDS Configuration Generated](#-mds-configuration-generated)
- [Template](#-template)
- [Dual-Fabric SAN Support](#-dual-fabric-san-support-san-a--san-b)
- [Troubleshooting](#-troubleshooting)
- [Testing (Molecule)](#-testing-molecule)
- [License](#-license)
- [Author](#-author)

---

## ⚠️ Disclaimer

This Ansible role is provided as an example implementation for reference 
purposes only. Users are responsible for thoroughly testing the role in a safe, 
isolated environment before applying it to production systems. You must fully 
understand the potential consequences and risks associated with automated SAN 
zoning operations, including but not limited to data availability, 
storage connectivity, and network configuration changes. 
The author accepts no liability for any damages, data loss, 
service disruptions, or other consequences resulting from the use or 
modification of this role. Use at your own risk.

## 📖 Overview

This Ansible role automates the complete FC SAN provisioning and zoning workflow:

1. **Gather HBA Ports** - Connects to Dell iDRAC via the `dellemc.openmanage`
   collection to discover online (logged-in) FC HBA ports and their WWPNs.

2. **Query PowerMax Port Group** - Uses `ansible.builtin.uri` to call the
   Dell PowerMax Unisphere Enhanced REST API and retrieve the target storage
   port WWNs from a specified port group.

2b. **Check Switch FLOGI Database** *(optional, enabled by default)* - Queries
    the MDS switch's FLOGI (Fabric Login) database to discover which HBAs and
    storage ports are logged into THIS specific switch. Filters both lists so
    zones are only created between ports on the same fabric. Essential for
    dual-fabric (SAN-A / SAN-B) setups.

3. **Build Zone Definitions** - Computes 1:1 zone mappings (each host HBA
   paired with each storage port) with a consistent naming convention.
   Normalises all WWNs to Cisco MDS colon-delimited lowercase format.
   Builds a separate colon-stripped initiator list for PowerMax.

4. **Preview Changes** - Renders the full proposed configuration (PowerMax
   host creation + NX-OS zone config), displays it to the operator, and
   saves it to a local file for review.

5. **Confirm** - Pauses and prompts the operator for confirmation before
   applying any changes (skipped when `auto_apply: true`).

6. **Create PowerMax Host** - Uses `dellemc.powermax.host` to create or
   update the host object on the PowerMax array with the discovered HBA
   initiator WWNs (raw hex format, no colons).

7. **Configure Cisco MDS** - Pushes device-aliases, zones, and zoneset
   updates to a Cisco MDS switch using the `cisco.nxos` collection.



## 🔄 Plan / Apply Workflow

By default the role runs in **interactive** mode - it gathers all data,
builds the zone plan, shows you exactly what will be done to both
PowerMax and the MDS switch, and waits for you to confirm.

```
                    auto_apply: false (default)
                    ===========================

 Step 1-2:  Gather HBA ports, query PowerMax port group
               |
 Step 2b:   Query FLOGI database on this switch (if filter_by_switch_logins=true)
            Filter HBAs and storage ports to those logged into this fabric
               |
            (If no ports match this fabric → skip remaining steps for this switch)
               |
 Step 3:    Build 1:1 zone definitions from filtered ports
               |
 Step 3b:   Display full proposed config (PowerMax host + NX-OS zones)
            Save config to /tmp/{server_name}_{switch_name}_zone_plan.cfg
               |
 Step 3c:   >>> PAUSE - "Apply these changes? [yes]" <<<
               |
            Enter / 'yes'  -->  Step 4: Create PowerMax host
                                Step 5: Apply zones to MDS
            'no' / other   -->  Abort (no changes made)
            Ctrl+C -> A    -->  Abort (no changes made)


                    auto_apply: true
                    ================

 Step 1-2:  Gather HBA ports, query PowerMax port group
               |
 Step 2b:   Query FLOGI database, filter to logged-in ports
               |
 Step 3:    Build zone definitions
               |
 Step 3b:   Display full proposed config (PowerMax host + NX-OS zones)
            Save config to /tmp/{server_name}_{switch_name}_zone_plan.cfg
               |
 Step 4:    Create PowerMax host immediately
 Step 5:    Apply zones to MDS immediately
```

### 🎯 When to use each mode

| Mode | `auto_apply` | Use case |
|------|-------------|----------|
| Interactive (default) | `false` | First runs, unfamiliar environments, production |
| Auto-apply | `true` | Trusted environments, CI/CD pipelines, bulk provisioning |

### 🔧 Switching modes

```bash
# Interactive (default) - review and confirm
ansible-playbook site.yml -i inventory.yml

# Auto-apply via extra var override
ansible-playbook site.yml -i inventory.yml -e auto_apply=true

# Or set it permanently in your playbook/group_vars
```

## 🏷️ Naming Convention

The role uses the **Host_HBA_Dir_Port** naming pattern:

| Element | Format | Example |
|---------|--------|---------|
| Host HBA alias | `{server_name}_{HBA#}` | `esx01_HBA0` |
| Storage port alias | `{serial_last4}_{Director}_{Port}` | `0949_OR2C_4` |
| Zone name | `{hba_alias}_{target_alias}` | `esx01_HBA0_0949_OR2C_4` |

For a host with 2 HBAs and a port group with 2 storage ports, 4 zones are created:

```
esx01_HBA0_0949_OR2C_4    (HBA0 <-> OR-2C:4)
esx01_HBA0_0949_OR1C_0    (HBA0 <-> OR-1C:0)
esx01_HBA1_0949_OR2C_4    (HBA1 <-> OR-2C:4)
esx01_HBA1_0949_OR1C_0    (HBA1 <-> OR-1C:0)
```

## 📦 Requirements

Minimum Unisphere for PowerMax version: 10.3

### 📚 Ansible Collections

```bash
ansible-galaxy collection install dellemc.openmanage
ansible-galaxy collection install dellemc.powermax
ansible-galaxy collection install cisco.nxos
ansible-galaxy collection install ansible.netcommon
```

### 🔢 Minimum Versions

- Ansible >= 2.14
- dellemc.openmanage >= 7.0.0
- dellemc.powermax >= 3.0.0
- cisco.nxos >= 5.0.0

### 🏗️ Infrastructure

- Dell server with iDRAC and FC HBA(s) installed
- Dell PowerMax with Unisphere for PowerMax (REST API enabled)
- Cisco MDS switch with NX-API or SSH access

## ⚙️ Role Variables

### ✅ Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `idrac_host` | iDRAC IP address or hostname | `10.0.0.100` |
| `idrac_password` | iDRAC password | Use Ansible Vault |
| `server_name` | Custom prefix for alias/zone names | `esx01` |
| `unisphere_host` | Unisphere IP address or hostname | `192.168.1.100` |
| `unisphere_password` | Unisphere password | Use Ansible Vault |
| `powermax_serial` | PowerMax 12-digit serial number | `000120200949` |
| `powermax_port_group` | Port group name to query | `GKs_PG` |
| `zoneset_name` | Active zoneset to append zones to | `prod_zoneset` |
| `mds_vsan_id` | VSAN ID for zone creation | `100` |

### 🛠️ Optional Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `auto_apply` | `false` | Skip confirmation prompt and apply immediately |
| `filter_by_switch_logins` | `true` | Query FLOGI database to filter ports by fabric login. Set `false` to create zones for all HBA x port combinations. |
| `preview_output_dir` | `/tmp` | Directory where the config preview file is saved |
| `powermax_host_name` | `""` (uses `server_name`) | Host object name on PowerMax array |
| `idrac_user` | `root` | iDRAC username |
| `unisphere_port` | `8443` | Unisphere HTTPS port |
| `unisphere_user` | `smc` | Unisphere username |
| `unisphere_verifycert` | `false` | Validate Unisphere TLS certificate |
| `zoneset_action` | `activate` | Set to `no_activate` to skip zoneset activation |

## 🚀 Usage

### 📄 Example Playbook

```yaml
---
- name: Automated FC SAN Zoning
  hosts: mds_switches
  gather_facts: false
  collections:
    - cisco.nxos
    - dellemc.openmanage
    - dellemc.powermax

  roles:
    - role: san_zoning
      vars:
        auto_apply: false  # Set true to skip confirmation prompt
        filter_by_switch_logins: true  # Query FLOGI to filter by fabric (default)
        idrac_host: "10.0.0.100"
        idrac_user: "root"
        idrac_password: "{{ vault_idrac_password }}"
        server_name: "esx01"
        unisphere_host: "192.168.1.100"
        unisphere_port: 8443
        unisphere_user: "smc"
        unisphere_password: "{{ vault_unisphere_password }}"
        unisphere_verifycert: false
        powermax_serial: "000120200949"
        powermax_port_group: "GKs_PG"
        powermax_host_name: "esx01"
        mds_vsan_id: 100
        zoneset_name: "prod_zoneset"
        zoneset_action: "activate"
```

### 🔌 Example Inventory (Single Switch)

```yaml
# inventory.yml
all:
  children:
    mds_switches:
      hosts:
        mds-switch-01:
          ansible_host: 10.0.0.200
          ansible_network_os: cisco.nxos.nxos
          ansible_connection: ansible.netcommon.network_cli
          ansible_user: admin
          ansible_password: "{{ vault_mds_password }}"
          ansible_become: true
          ansible_become_method: enable
```

### 🔌 Example Inventory (Dual-Fabric SAN-A / SAN-B)

```yaml
# inventory.yml - dual-fabric setup
# The role runs once per switch. FLOGI filtering automatically discovers
# which HBAs and storage ports are on each fabric.
all:
  children:
    mds_switches:
      hosts:
        SAN-A:
          ansible_host: 10.0.0.200
          ansible_network_os: cisco.nxos.nxos
          ansible_connection: ansible.netcommon.network_cli
          ansible_user: admin
          ansible_password: "{{ vault_mds_password }}"
          ansible_become: true
          ansible_become_method: enable
          # Per-switch overrides (optional):
          zoneset_name: "fabric_a_zoneset"
        SAN-B:
          ansible_host: 10.0.0.201
          ansible_network_os: cisco.nxos.nxos
          ansible_connection: ansible.netcommon.network_cli
          ansible_user: admin
          ansible_password: "{{ vault_mds_password }}"
          ansible_become: true
          ansible_become_method: enable
          zoneset_name: "fabric_b_zoneset"
```

### ▶️ Running the Playbook

```bash
# Interactive mode (default) - review plan, confirm, then apply
ansible-playbook site.yml -i inventory.yml

# Auto-apply mode - skip confirmation (trusted/CI environments)
ansible-playbook site.yml -i inventory.yml -e auto_apply=true

# Disable FLOGI filtering (revert to all HBA x port combinations)
ansible-playbook site.yml -i inventory.yml -e filter_by_switch_logins=false

# Dry-run (check mode) to preview changes without touching MDS
ansible-playbook site.yml -i inventory.yml --check --diff

# Verbose output to see all debug messages and raw API responses
ansible-playbook site.yml -i inventory.yml -v

# With Ansible Vault for passwords
ansible-playbook site.yml -i inventory.yml --ask-vault-pass
```

## 🔌 PowerMax API Details

The role queries the Unisphere Enhanced REST API at:

```
GET https://{host}:{port}/univmax/rest/v1/systems/{serial}/port-groups
    ?select=ports,ports.id,ports.port_number,ports.port_identifier,
            ports.type,ports.protocol,ports.director,ports.director.id,
            ports.director.resource_type
    &filter=id eq {port_group_name}
```

The `port_identifier` field in each port object contains the FC WWN of the
storage port, which is used as the target PWWN in device-alias and zone
definitions.

### 📊 Example API Response (port group with 2 ports)

```json
{
  "results": [{
    "id": "GKs_PG",
    "resource_type": "port-groups",
    "protocol": "SCSI_FC",
    "num_of_ports": 2,
    "ports": [
      {
        "port_identifier": "5000097410043444",
        "port_number": "4",
        "director": {"id": "OR-2C"},
        "protocol": "Host_SCSI_FC"
      },
      {
        "port_identifier": "5000097410043400",
        "port_number": "0",
        "director": {"id": "OR-1C"},
        "protocol": "Host_SCSI_FC"
      }
    ]
  }]
}
```

## 🖥️ PowerMax Host Creation

The role creates (or updates) a host object on the PowerMax array using the
`dellemc.powermax.host` module. The HBA initiator WWNs discovered from
iDRAC are passed in **raw hex format without colons**, as required by the
module.

### 🔢 WWN Format Handling

Different systems use different WWN formats. The role normalises everything:

| Source | Raw Format | For MDS (colon) | For PowerMax (no colon) |
|--------|-----------|-----------------|------------------------|
| iDRAC | `20:00:00:25:B5:AA:00:01` | `20:00:00:25:b5:aa:00:01` | `200000025b5aa0001` |
| PowerMax API | `50000972100ed401` | `50:00:09:72:10:0e:d4:01` | `50000972100ed401` |

The `dellemc.powermax.host` task runs with:

```yaml
dellemc.powermax.host:
  host_name: "esx01"
  initiators:
    - "200000025b5aa0001"
    - "200000025b5aa0002"
  initiator_state: "present-in-host"
  state: "present"
```

If the host already exists on the array, new initiators are added without
removing existing ones (`initiator_state: present-in-host`).

## ⚡ MDS Configuration Generated

The role generates and applies the following NX-OS configuration:

```
! Device-aliases
device-alias database
  device-alias name esx01_HBA0 pwwn 20:00:00:25:b5:aa:00:01
  device-alias name esx01_HBA1 pwwn 20:00:00:25:b5:aa:00:02
  device-alias name 0949_OR2C_4 pwwn 50:00:09:74:10:04:34:44
  device-alias name 0949_OR1C_0 pwwn 50:00:09:74:10:04:34:00
device-alias commit

! Zones (1:1)
zone name esx01_HBA0_0949_OR2C_4 vsan 100
  member device-alias esx01_HBA0
  member device-alias 0949_OR2C_4
zone name esx01_HBA0_0949_OR1C_0 vsan 100
  member device-alias esx01_HBA0
  member device-alias 0949_OR1C_0
zone name esx01_HBA1_0949_OR2C_4 vsan 100
  member device-alias esx01_HBA1
  member device-alias 0949_OR2C_4
zone name esx01_HBA1_0949_OR1C_0 vsan 100
  member device-alias esx01_HBA1
  member device-alias 0949_OR1C_0

! Zoneset
zoneset name prod_zoneset vsan 100
  member esx01_HBA0_0949_OR2C_4
  member esx01_HBA0_0949_OR1C_0
  member esx01_HBA1_0949_OR2C_4
  member esx01_HBA1_0949_OR1C_0

! Activate
zoneset activate name prod_zoneset vsan 100
```

## 📝 Template

The role includes a Jinja2 template (`templates/zone_config.j2`) that can
generate a full NX-OS configuration preview. This is useful for auditing
or manual review before applying changes.

## 🔀 Dual-Fabric SAN Support (SAN-A / SAN-B)

In a typical dual-fabric SAN environment, redundancy is achieved by connecting
each host HBA to a different fabric and each PowerMax director pair to different
fabrics:

```
                        ┌─────────┐
          HBA0 ────────►│  SAN-A  │◄──── OR-2C:4, OR-1C:0
  Host                  │  (MDS)  │                          PowerMax
          HBA1 ────────►│  SAN-B  │◄──── OR-2D:4, OR-1D:0
                        └─────────┘
```

The role supports this natively using Ansible's inventory-based host targeting:

1. **Put both switches in the `mds_switches` inventory group** - Ansible
   runs the role once per switch automatically.

2. **FLOGI filtering discovers the fabric topology** - On each switch,
   `show flogi database vsan <id>` reveals which HBAs and storage ports
   are logged into that fabric. The role filters both lists before building
   zones.

3. **Each switch gets only its fabric's zones** - SAN-A gets zones for
   HBA0 x {OR-2C:4, OR-1C:0}. SAN-B gets zones for HBA1 x {OR-2D:4, OR-1D:0}.

### 💡 Dual-Fabric Example

With 2 HBAs and 4 storage ports split across two fabrics:

```
Switch SAN-A (FLOGI shows: HBA0, OR-2C:4, OR-1C:0):
  → 2 zones: esx01_HBA0_0949_OR2C_4, esx01_HBA0_0949_OR1C_0

Switch SAN-B (FLOGI shows: HBA1, OR-2D:4, OR-1D:0):
  → 2 zones: esx01_HBA1_0949_OR2D_4, esx01_HBA1_0949_OR1D_0
```

Without FLOGI filtering (`filter_by_switch_logins: false`), you would get
8 zones on each switch (all 2x4 combinations), including cross-fabric zones
that would never work.

### 🔧 Per-Switch Variables

Variables like `zoneset_name` and `mds_vsan_id` can differ between fabrics.
Use Ansible `host_vars` in the inventory:

```yaml
mds_switches:
  hosts:
    SAN-A:
      ansible_host: 10.0.0.200
      zoneset_name: "fabric_a_zoneset"
      mds_vsan_id: 100
    SAN-B:
      ansible_host: 10.0.0.201
      zoneset_name: "fabric_b_zoneset"
      mds_vsan_id: 200
```

### 📊 FLOGI Database

The role parses `show flogi database vsan <id>` output which looks like:

```
INTERFACE  VSAN  FCID       PORT NAME               NODE NAME
fc1/1      100   0x610000   20:00:00:25:b5:aa:00:01 20:00:00:25:b5:aa:00:00
fc1/3      100   0x610020   50:00:09:74:10:04:34:44 50:00:09:74:10:04:34:40
fc1/5      100   0x610040   50:00:09:74:10:04:34:00 50:00:09:74:10:04:34:00
```

The PORT NAME column contains the PWWN which is matched against the
discovered HBA and storage port WWNs. Run with `-v` to see the raw
FLOGI output and filtering results.

## 🔍 Troubleshooting

### ❌ No FC ports found from iDRAC

- Verify the server has FC HBAs installed
- Check iDRAC firmware version (the FC port key name may vary)
- Run with `-v` to see raw iDRAC response keys
- Ensure FC ports are cabled and linked up

### ❌ Port group not found on PowerMax

- Verify `powermax_serial` and `powermax_port_group` values
- Test the API URL directly in a browser or curl
- Check Unisphere credentials and network connectivity

### ❌ MDS connection failures

- Ensure NX-API or SSH is enabled on the MDS switch
- Verify `ansible_network_os`, `ansible_connection`, and credentials
- Test with `ansible mds-switch-01 -m cisco.nxos.nxos_facts -i inventory.yml`

### ❌ Device-alias commit failures

- Some MDS configurations use `device-alias mode enhanced` which requires
  explicit commit (the role includes this step)
- Check for conflicting device-alias names already in the database

### ⚠️ FLOGI filtering shows no ports on a switch

- This is **normal** in a dual-fabric setup - each switch only sees its own
  fabric's devices. The role skips zoning gracefully for that switch.
- If **no** ports appear on **any** switch, verify:
  - FC cables are physically connected and linked up
  - The correct `mds_vsan_id` is specified (FLOGI is per-VSAN)
  - Ports are in the correct VSAN on the switch
  - Run `show flogi database vsan <id>` manually on the switch to verify
- Run the playbook with `-v` to see the raw FLOGI output and filtering details

### ⚠️ Zoning skipped on both switches

- If all steps are skipped on both switches, the HBA and/or storage port
  WWNs are not being found in the FLOGI database. Common causes:
  - WWN format mismatch (the role normalises automatically, but verify
    with `-v` output)
  - Wrong VSAN ID - ports may be in a different VSAN than expected
  - Set `filter_by_switch_logins: false` to bypass FLOGI filtering and
    create zones for all port combinations (useful for debugging)

## 🧪 Testing (Molecule)

The role includes a comprehensive [Molecule](https://molecule.readthedocs.io/)
test suite with three scenarios. All tests use the `delegated` driver (no
Docker/Podman required) and mock external module calls so they can run
anywhere without real hardware.

### 📋 Prerequisites

```bash
pip install molecule ansible-core
```

### ▶️ Running Tests

```bash
cd roles/san_zoning

# Run the default scenario
molecule test

# Run a specific scenario
molecule test -s dual_fabric
molecule test -s validation

# Run all scenarios
molecule test --all

# Run only converge (skip destroy/verify) for development
molecule converge
molecule converge -s dual_fabric
```

### 📋 Scenarios

| Scenario | What it tests |
|----------|--------------|
| `default` | Core computation logic: WWN normalisation (upper-case, raw hex, already-normalised), zone definition building (N x M zones), alias naming convention, PowerMax initiator list (colon stripping), host name resolution, preview config file generation, custom `powermax_host_name` override |
| `dual_fabric` | FLOGI-based port filtering: FLOGI output parsing, per-fabric HBA/port filtering, cross-fabric isolation (SAN-A gets only Fabric A zones), `_skip_switch_zoning` flag when no ports match, partial match (HBA matches but no storage ports), empty FLOGI results |
| `validation` | Variable validation and edge cases: missing required variables trigger assertion failures, empty HBA/port lists trigger build failures, asymmetric zone counts (1x3, 3x1), multi-port same-director naming, serial suffix extraction |

### 🏗️ Test Architecture

Since the role interacts with real hardware (Dell iDRAC, PowerMax Unisphere,
Cisco MDS switches), the molecule tests use **mock data injection**:

1. `host_hba_list` and `storage_ports` are pre-set with mock data (skipping
   `gather_hba.yml` and `gather_powermax.yml` which call real modules)
2. `build_zoning.yml` is run via `include_role tasks_from:` to test the
   computational logic in isolation
3. FLOGI filtering logic is tested inline using the same Jinja2 expressions
   as `check_switch_logins.yml` with simulated `show flogi database` output
4. Assertions verify zone definitions, WWN formats, naming conventions, and
   edge-case handling

## 📜 License

Apache-2.0

## 👤 Author

paule.martin@dell.com

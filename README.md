# Network Data Collection & Reporting with Ansible

This repository demonstrates how to programmatically **gather operational facts, execute show commands, and generate structured reports** from Cisco IOS-XE devices using Ansible. Instead of manually parsing CLI outputs, these playbooks automate network visibility and documentation.

## Network Topology

The collection playbooks are executed from a Linux Student Workstation and target a 3-router Cisco CSR1000v network topology:

<img src="network_topology.png" alt="Network Topology" width="900">

### Automation Environment Details:
* **Ansible Control Node (Linux):** 10.254.0.10/24 (`ens192`)
* **Managed Routers:** R1 (`10.254.0.1`), R2 (`10.254.0.2`), R3 (`10.254.0.3`)

---

## Inventory Structure (`inventoryfile`)

The static inventory utilizes hierarchical grouping (`[cpe]` and `[core]` under `[usa:children]`) and global variables (`[all:vars]`) to manage standard connection definitions (`network_cli` and `ios` operating system parameters) across all targets.

---

## Playbooks Overview

### 1. Granular Fact Gathering (`get_facts.yml`)
Demonstrates how to extract internal device metadata using the `cisco.ios.ios_facts` module.
* **Key Concept:** Optimizes collection logic by utilizing `gather_subset` filters (e.g., fetching only `config` or explicitly skipping heavy hardware queries with `"!hardware"`). This showcases how to reduce CPU load on production routers during automation runs.

### 2. Operational Command Execution (`show_commands.yml`)
Executes standard non-config operational commands (`show version`, `show ip interface brief`) via the `cisco.ios.ios_command` module.
* **Key Concept:** Registers the multi-line result into a variable and uses array indexing (`output["stdout"][1]`) to target and view a specific command's output precisely.

### 3. Automated Data Logging (`save_show_commands.yml`)
Extends command execution by saving the live state back to the management station.
* **Key Concept:** Uses the `ansible.builtin.copy` module to dynamically write the captured interface brief output into localized text files formatted as `./outputs/{{ inventory_hostname }}.txt`.

### 4. Dynamic Report Generation (`report.yml`)
Converts raw network parameters into clean, human-readable documentation.
* **Key Concept:** Uses `set_fact` alongside built-in documentation variables (`ansible_net_version`, `ansible_net_serialnum`) to programmatically render an ASCII text table report per device on the fly.

---

## How to Run

Run any analytics or reporting playbook with the following command syntax:

```bash
# Example: Gather facts and generate device health reports
ansible-playbook -i inventoryfile report.yml

# Example: Run operational checks and backup outputs
ansible-playbook -i inventoryfile save_show_commands.yml

# Sanctuary

**Sanctuary** is a personal infrastructure and cybersecurity workspace. It brings together infrastructure-as-code, configuration management, homelab service deployment, and documented security investigations in one repository.

The repository is organized around three areas:

- **Infrastructure** — Terraform definitions for a Proxmox VE environment, virtual machines, LXC containers, network segmentation, SDN, and firewall resources.
- **Configuration management** — Ansible inventory, shared host configuration, and playbooks for deploying selected services.
- **Cybersecurity research** — Investigation notes, case studies, technical reports, evidence indexes, indicators of compromise, and defensive response material.

> This repository is a working lab and research archive, not a turnkey production platform. Review every configuration and adapt it to your own environment before applying it.

## Repository layout

```text
sanctuary/
├── ansible/
│   ├── group_vars/
│   │   └── all/
│   ├── ansible.cfg
│   ├── hosts.yml
│   ├── playbook.yml
│   └── requirements.txt
├── cyber/
│   ├── adware-analysis/
│   ├── ctf/
│   ├── mediagalaxy-ecommerce-fraud-forensics/
│   ├── openid-mitm-phishing-forensics/
│   └── task-scam-infrastructure-analysis/
├── terraform/
│   ├── modules/
│   │   ├── hybrid_tunnel/
│   │   ├── network_segment/
│   │   ├── proxmox_firewall/
│   │   ├── proxmox_lxc/
│   │   ├── proxmox_sdn/
│   │   └── proxmox_vm/
│   ├── ad.tf
│   ├── main.tf
│   ├── providers.tf
│   └── variables.tf
└── LICENSE
```

## Infrastructure

The Terraform configuration uses the [bpg/proxmox](https://registry.terraform.io/providers/bpg/proxmox/latest) provider to describe Proxmox VE resources.

The current configuration includes:

- Proxmox virtual machines and LXC containers.
- OPNsense firewall infrastructure, with Suricata identified as the IDS/IPS component.
- Dedicated network segments for management, core workloads, cyber range activities, DMZ services, and IoT.
- Proxmox SDN and firewall modules.
- A hybrid tunnel module.
- Windows-based Active Directory lab systems, including a domain controller, member server, and client.
- Supporting services such as Wazuh, Prometheus/Grafana/Loki monitoring, Home Assistant, Mosquitto, and ESPHome.

The network definitions currently describe these segments:

| VLAN | Purpose | Network |
|---:|---|---|
| 10 | Management and shared services | `10.10.10.0/24` |
| 20 | Core workloads | `10.10.20.0/24` |
| 30 | Cyber range and malware analysis | `10.10.30.0/24` |
| 40 | DMZ and honeypots | `10.10.40.0/24` |
| 50 | IoT and edge devices | `10.10.50.0/24` |

These are lab defaults, not values to copy into an unrelated network without checking for address conflicts and security implications.

## Configuration management

Ansible is used to configure selected Linux hosts and deploy services with Docker Compose.

The current playbook includes deployment tasks for:

- **Monitoring:** Prometheus, Grafana, Loki, and Grafana Alloy.
- **Home automation:** Home Assistant.

The inventory also documents the wider lab, including network, observability, IoT, and Windows guest groups.

## Cybersecurity research

The `cyber/` directory contains separate investigations and learning exercises. Each case directory maintains its own supporting documents and evidence.

| Area | Description |
|---|---|
| [Adware analysis](cyber/adware-analysis/) | Android application and advertising-behavior investigation, with supporting proof and a technical write-up. |
| [CTF](cyber/ctf/) | Challenge notes, write-ups, and helper scripts. |
| [Media Galaxy e-commerce fraud forensics](cyber/mediagalaxy-ecommerce-fraud-forensics/) | Phishing and e-commerce fraud case documentation, evidence analysis, disclosure records, IOCs, and an incident-response playbook. |
| [OpenID / phishing forensics](cyber/openid-mitm-phishing-forensics/) | Documentation of a Steam-themed adversary-in-the-middle phishing case. |
| [Task-scam infrastructure analysis](cyber/task-scam-infrastructure-analysis/) | Research notes covering a suspected task-scam platform and its exposed functionality. |

The case material is intended for analysis, learning, and defensive response. Indicators can become stale; validate them independently before using them in production detection or blocking rules.

## Prerequisites

Install the tools relevant to the part of the repository you intend to use.

### Infrastructure

- Proxmox VE with API access.
- Terraform **1.8.0 or later**.
- The Terraform provider `bpg/proxmox` (declared in the configuration).
- A Proxmox API token with permissions appropriate to the resources being managed.
- SSH access to the Proxmox node for provider operations.

### Ansible

- Python 3.
- Ansible Core **2.16 or later, below 3.0**.
- `pywinrm` for the Windows inventory connection.
- SSH access to Linux targets and appropriately configured WinRM access for Windows targets.
- Docker Engine and Docker Compose on deployment targets, installed by the relevant playbook tasks where supported.

### Cybersecurity material

Requirements vary by case. Refer to the README or write-up inside the relevant case directory before running scripts or reproducing an investigation.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/stefanutm/sanctuary.git
cd sanctuary
```

### 2. Configure Terraform

Move into the Terraform directory:

```bash
cd terraform
```

Provide the Proxmox endpoint, API token, and any environment-specific values using environment variables or a private `terraform.tfvars` file.

For example, using environment variables:

```bash
export TF_VAR_proxmox_endpoint="https://YOUR-PROXMOX-HOST:8006/"
export TF_VAR_proxmox_api_token="USER@REALM!TOKEN_ID=YOUR_TOKEN_SECRET"
export TF_VAR_proxmox_insecure="false"
```

Then review and validate the configuration:

```bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan
```

**Review the plan before applying it.** Terraform may create, modify, or destroy infrastructure. Do not run `terraform apply` until the target node, storage, templates, bridges, VLANs, VM IDs, IP addresses, and permissions have been checked.

### 3. Configure Ansible

From the repository root, install the declared Python dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r ansible/requirements.txt
```

Review and adapt the inventory and shared variables:

- `ansible/hosts.yml`
- `ansible/group_vars/all/main.yml`

The example inventory contains lab-specific hostnames, addresses, VM IDs, and connection settings. Replace these with values from your own environment.

Check connectivity before running a playbook:

```bash
cd ansible
ansible all -m ping
```

Run the playbook only against the intended hosts:

```bash
ansible-playbook playbook.yml --limit observability --ask-vault-pass
```

The playbook expects a Grafana administrator password to be supplied as `grafana_admin_password`. Store secrets in Ansible Vault or another secure secret-management mechanism; do not commit plaintext credentials.

## Secrets and local configuration

Some configuration files are examples or contain environment-specific defaults. Before using this repository:

1. Review `ansible/group_vars/all/vault.yml.example` and create a private Vault file for your environment.
2. Keep API tokens, passwords, private keys, and other credentials out of Git.
3. Use private variable files or environment variables for Terraform inputs.
4. Restrict access to state files and generated inventories; Terraform state can contain sensitive values.
5. Rotate any credential immediately if it has been exposed.

Do not assume that a value is safe to publish merely because it appears in a lab configuration.

## Safety and responsible use

- Use the infrastructure code only on systems and networks you own or are explicitly authorized to administer.
- Run malware-related analysis in an isolated, disposable environment.
- Do not execute unknown samples on production devices or networks.
- Treat collected files, domains, URLs, and other indicators as untrusted data.
- Preserve evidence integrity and clearly distinguish observed facts from hypotheses or attribution.
- Review firewall rules and network exposure before deploying services.

## Project status

Sanctuary is an evolving personal lab and research repository. Components may be incomplete, environment-specific, or under active revision. The documentation in each subdirectory is the source of truth for that individual project.

## License

See [LICENSE](LICENSE) for the licensing terms.

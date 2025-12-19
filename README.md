# Synthetic Wazuh Log Dataset Generator

This directory contains tools to generate synthetic Wazuh log data for testing and training incident response systems.

## Overview

The generator creates **15,000 synthetic Wazuh log entries** distributed across:
- **15 Enterprise ATT&CK techniques**
- **15 Mobile ATT&CK techniques**
- **15 ICS ATT&CK techniques**

Total: **45 MITRE techniques** with ~333 logs per technique.

## Features

- **Realistic log formats**: Mix of Windows (Sysmon) and Linux (PAM/auth) log formats
- **Proportional distribution**: Logs distributed evenly across all 45 techniques
- **Realistic data**: 
  - Random but realistic IP addresses, timestamps, agent IDs
  - Varied process names, user accounts, compliance tags
  - Proper MITRE ATT&CK mappings
- **Ready for IR systems**: Structured JSON format compatible with incident response workflows

## Requirements

```bash
pip install mitreattack-python
```

## Usage

```bash
cd datasets
python generate_synthetic_wazuh_logs.py
```

The script will:
1. Load MITRE techniques from `source/bin/enterprise_attack.json`, `mobile_attack.json`, and `ics_attack.json`
2. Validate techniques have mitigations (ensures they can be mapped later)
3. Randomly select 15 techniques from each framework (preferring those with mitigations)
4. Generate 15,000 synthetic logs proportionally distributed
5. Save logs to `datasets/synthetic_wazuh_logs.json`
6. Save technique metadata to `datasets/technique_metadata.json` (for mitigation mapping)

## Output

The script generates two files:

### 1. `synthetic_wazuh_logs.json`
Contains an array of log entries in Wazuh format:

```json
[
  {
    "agent": {
      "id": "027",
      "ip": "192.168.1.125",
      "name": "agent_c4fd1785-77e0-482b-a10d-af903fc6ab09"
    },
    "data": { ... },
    "id": "1763953735.8338791",
    "rule": {
      "description": "...",
      "mitre": {
        "id": ["T1110"],
        "tactic": ["Credential Access"],
        "technique": ["Brute Force"]
      },
      ...
    }
  },
  ...
]
```

### 2. `technique_metadata.json`
Contains metadata about all MITRE techniques used, including:
- Technique ID and name
- Framework (Enterprise/Mobile/ICS)
- Tactics and descriptions
- Mitigation counts
- STIX IDs for mapping to mitigations
- Log counts per technique

This file is essential for mapping techniques to their mitigations later. Example:

```json
{
  "generated_at": "2025-11-28T...",
  "total_techniques": 45,
  "techniques": [
    {
      "id": "T1110",
      "name": "Brute Force",
      "description": "Adversaries may use brute force...",
      "framework": "enterprise",
      "tactic": "Credential Access",
      "tactics": ["Credential Access"],
      "mitigation_count": 4,
      "stix_id": "attack-pattern--...",
      "log_count": 333
    }
  ]
}
```

## Mapping to Mitigations

The techniques in the generated logs are **REAL MITRE techniques** that can be mapped to mitigations using the MITRE ATT&CK framework. Use the `technique_metadata.json` file which contains:
- **STIX IDs**: Use these to query the MITRE data for mitigations
- **Technique IDs**: Standard MITRE IDs (e.g., T1110, T1055)
- **Mitigation counts**: Shows how many mitigations exist for each technique

Example code to map techniques to mitigations:

```python
from mitreattack.stix20 import MitreAttackData

# Load MITRE data
mitre_data = MitreAttackData("source/bin/enterprise_attack.json")

# Get technique by ID
technique = mitre_data.get_object_by_attack_id("T1110", "attack-pattern")

# Get mitigations for this technique
mitigations = mitre_data.get_mitigations_mitigating_technique(technique.id)

# Or use STIX ID from metadata
technique = mitre_data.get_object_by_stix_id(stix_id)
mitigations = mitre_data.get_mitigations_mitigating_technique(technique.id)
```

## Log Format Details

### Windows Logs (50%)
- Sysmon event format with `data.win` structure
- Process access events (Event ID 10)
- Includes call traces, process GUIDs, user accounts
- Compliance tags: GDPR, HIPAA, PCI DSS, NIST 800-53, TSC

### Linux Logs (50%)
- PAM/authentication log format
- SSH login attempts, authentication failures
- Includes source IPs, user IDs, TTY information
- Same compliance framework tags

## Statistics

After generation, the script prints:
- Total logs generated
- Distribution by platform (Windows/Linux)
- Distribution by MITRE framework (Enterprise/Mobile/ICS)
- Top 10 techniques by log count

## Use Cases

- **Training ML models** for incident detection
- **Testing IR playbooks** against diverse attack scenarios
- **Validating SIEM rules** and detection logic
- **Benchmarking** incident response systems
- **Development** of security automation tools

## Notes

- Logs are randomly generated but maintain realistic structure
- Timestamps are distributed over the last 30 days
- IP addresses use common private ranges
- MITRE technique mappings are accurate
- Each log entry is unique with randomized identifiers


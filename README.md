# wazuh-home-lab

A home SOC lab built on my own PC with Wazuh and a Windows endpoint, to practice detection and map alerts to MITRE ATT&CK.

**Status: in progress**

## Lab setup
- Host: PC with Intel i5, 16 GB RAM
- Software: VirtualBox
- Wazuh 5.0 OVA: 5 GB RAM, 2 CPU
- Network: Host-only (private, attacks stay inside my PC)

## Progress
- [x] Wazuh server installed and dashboard working
- [x] Windows VM
- [ ] Wazuh agent and Sysmon
- [ ] First Atomic Red Team test
- [ ] Incident write-up (alert, rule ID, MITRE technique, L1 action)

## Wazuh server installed and dashboard working
![Wazuh dashboard](images/Dashboard.PNG)

## Windows VM
![Windows Vm](images/agent-enrolled.PNG)

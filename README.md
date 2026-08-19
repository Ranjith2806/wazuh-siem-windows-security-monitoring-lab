# Wazuh SIEM & Windows Security Monitoring Home Lab

## Overview

This project is a hands-on cybersecurity home lab built using **Wazuh SIEM** to monitor and investigate security activity on a Windows endpoint.

The lab consists of a **Wazuh Manager running on Ubuntu** and a **Wazuh Agent running on Windows**. I configured Windows security monitoring and File Integrity Monitoring (FIM), then generated controlled security events and investigated them through the Wazuh dashboard.

The project focuses on four security monitoring scenarios:

1. File Integrity Monitoring
2. Failed Login Detection
3. User Account Creation
4. Privileged Group Membership Change

---

## Lab Architecture

```text
                 ┌──────────────────────────┐
                 │     Wazuh Dashboard      │
                 │    Security Monitoring   │
                 └────────────┬─────────────┘
                              │
                              │
                 ┌────────────▼─────────────┐
                 │      Ubuntu VM            │
                 │      Wazuh Manager        │
                 │                           │
                 │  Log Collection            │
                 │  Alert Analysis            │
                 │  Security Monitoring       │
                 └────────────┬─────────────┘
                              │
                         Wazuh Agent
                              │
                 ┌────────────▼─────────────┐
                 │       Windows Host        │
                 │       Wazuh Agent         │
                 │                           │
                 │  Windows Security Logs    │
                 │  File Activity            │
                 └───────────────────────────┘

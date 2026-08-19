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
                 │      Ubuntu VM           │
                 │      Wazuh Manager       │
                 │                          │
                 │  Log Collection          │
                 │  Alert Analysis          │
                 │  Security Monitoring     │
                 └────────────┬─────────────┘
                              │
                         Wazuh Agent
                              │
                 ┌────────────▼─────────────┐
                 │       Windows Host       │
                 │       Wazuh Agent        │
                 │                          │
                 │  Windows Security Logs   │
                 │  File Activity           │
                 └──────────────────────────┘

```

## Technologies Used
 - Wazuh SIEM  
 - Wazuh Manager  
 - Wazuh Agent  
 - Ubuntu Linux  
 - Windows
 - Windows Event Viewer
 - Wazuh Discover
 - File Integrity Monitoring (FIM)
 - Windows Security Event Logs

## Security Monitoring Scenarios  
### 1. File Integrity Monitoring

Wazuh File Integrity Monitoring was configured to monitor a test directory on the Windows endpoint.

### Activities Tested
- File creation
- File modification
- File deletion

The monitored directory was used to generate controlled file activity. Wazuh detected the changes and generated corresponding security alerts.

The alerts provided information such as:

- Agent name
- File path
- File activity
- Event type
- Rule description
- Rule level
- Rule ID
### Evidence

The screenshot below shows Wazuh detecting file activity within the monitored Windows directory. The FIM alerts show file creation and deletion events, demonstrating that Wazuh can monitor changes to files on the Windows endpoint.

![File Integrity Monitoring](screenshots/01-file-integrity-monitoring.png)

### 2. Failed Login Detection

Controlled failed authentication attempts were generated on the Windows endpoint.

Windows Security Event ID 4625 was used to identify failed logon attempts.

### Investigation Process
1. Generated controlled failed login attempts.
2. Verified Event ID 4625 using Windows Event Viewer.
3. Located the corresponding event in Wazuh Discover.
4. Examined the available Windows security event details.

**Detection**  
Event ID: 4625

Description: An account failed to log on.

### Evidence

The screenshot below shows Wazuh detecting a Windows failed logon event. The event is identified by **Event ID 4625**, which indicates that an account failed to log on. This demonstrates Wazuh's ability to collect and investigate Windows authentication events.

![Failed Login Detection](screenshots/02-failed-login-4625.png)

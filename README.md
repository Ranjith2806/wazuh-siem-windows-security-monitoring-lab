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

### 3. User Account Creation Monitoring

A temporary Windows test account named WazuhTestUser was created for the lab.

Windows generated Security Event ID 4720, indicating that a user account was created.

### Investigation Process
1. Created the temporary test account.
2. Verified Event ID 4720 in Windows Event Viewer.
3. Searched for Event ID 4720 in Wazuh Discover.
4. Investigated the account creation event and associated account information.

**Detection**
Event ID: 4720

Description: A user account was created.

### Evidence

The screenshot below shows Wazuh detecting the creation of the temporary `WazuhTestUser` account. The event is identified by **Event ID 4720**, which indicates that a user account was created. This demonstrates Wazuh's ability to monitor and investigate Windows account-management activity.

![User Account Creation](screenshots/03-user-account-creation-4720.png)

### 4. Privileged Group Membership Change

The temporary WazuhTestUser account was intentionally added to the local Windows Administrators group to simulate a potentially suspicious privileged group membership change.

Windows generated Security Event ID 4732.

### Investigation Process
1. Added the temporary test account to the local Administrators group.
2. Verified Event ID 4732 in Windows Event Viewer.
3. Located the event in Wazuh Discover.
4. Investigated the affected security-enabled local group.

**Detection**  
Event ID: 4732

Description: A member was added to a security-enabled local group.

Target Group: Administrators

### Evidence

The screenshot below shows Wazuh detecting a change to a security-enabled local group. The event is identified by **Event ID 4732**, and the affected group is the local `Administrators` group. This demonstrates Wazuh's ability to monitor and investigate privileged group membership changes on a Windows endpoint.

![Administrator Group Change](screenshots/04-administrator-group-change-4732.png)

---

## Investigation Workflow  
The lab followed a basic SOC investigation workflow:

```
     Controlled Security Activity
                 │
                 ▼
       Windows Security Event
                 │
                 ▼
            Wazuh Agent
                 │
                 ▼
           Wazuh Manager
                 │
                 ▼
      Wazuh Alert / Discover
                 │
                 ▼
           Event Filtering
                 │
                 ▼
        Event Investigation   

```

## Skills Demonstrated
- SIEM deployment and configuration
- Wazuh Manager and Agent configuration
- Windows endpoint monitoring
- File Integrity Monitoring
- Windows Security Event Log analysis
- Authentication monitoring
- Account activity monitoring
- Privileged group monitoring
- Security event investigation
- Log filtering and querying
- Linux and Windows administration
- Basic SOC investigation workflow

## Key Learning Outcomes

This project provided hands-on experience with:
- Deploying a Wazuh SIEM environment.
- Connecting and monitoring a Windows endpoint.
- Configuring File Integrity Monitoring.
- Collecting and investigating Windows Security Events.
- Identifying failed authentication attempts.
- Detecting newly created user accounts.
- Monitoring changes to privileged local groups.
- Using Windows Event IDs to investigate security activity.
- Using a SIEM dashboard to filter and investigate security events.

## References

The initial Wazuh environment setup was based on a publicly available Wazuh home-lab guide used as a reference.




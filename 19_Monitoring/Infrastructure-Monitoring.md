
# 🖥️ Azure Infrastructure Monitoring

> **Azure Monitor | Infrastructure | DevOps | Cloud Architect**

## 1. Overview

**Definition:** Infrastructure Monitoring means monitoring the health, availability, and performance of underlying IT infrastructure such as Virtual Machines, Storage, Networking, and Databases.

## 2. Infrastructure Monitoring Components

| No. | Component | Explanation | Real-World Example |
|:---:|---|---|---|
| 1 | **Azure Monitor** | Centralized Azure monitoring service used to collect, analyze, and monitor infrastructure telemetry. | Monitor 50 Azure VMs. |
| 2 | **Azure Monitor Metrics** | Collects numerical performance measurements of Azure resources. | VM CPU utilization reaches 85%. |
| 3 | **Activity Log** | Records administrative and control-plane operations performed on Azure resources. | VM Start, Stop, Create, Delete. |
| 4 | **Log Analytics Workspace (LAW)** | Centralized destination for storing and querying supported logs using KQL. | Analyze error logs from multiple VMs. |
| 5 | **Azure Monitor Agent (AMA)** | Agent installed on supported VMs to collect guest OS performance counters and logs. | Collect Windows CPU, Memory and Event Logs. |
| 6 | **Data Collection Rule (DCR)** | Defines what data to collect, how to process it, and where to send it. | Collect CPU and Memory counters and send them to LAW. |
| 7 | **Diagnostic Settings** | Exports supported Azure resource logs and metrics to configured destinations. | Send Azure Firewall logs to LAW. |
| 8 | **VM Insights** | Provides VM performance, process and supported dependency monitoring experiences. | Check VM CPU and Disk performance. |
| 9 | **Network Watcher** | Provides network monitoring, diagnostics and connectivity troubleshooting. | Troubleshoot connectivity between two Azure VMs. |
| 10 | **Azure Monitor Alerts** | Evaluates configured conditions and generates alerts when thresholds or criteria are met. | Generate an alert when VM CPU exceeds 80%. |
| 11 | **Action Groups** | Defines notification and automation actions when an alert fires. | Send an email to the IT team. |
| 12 | **Workbooks** | Visualizes infrastructure metrics and logs through interactive charts and tables. | Create a dashboard for 100 Azure VMs. |

## 3. Infrastructure Monitoring – Practical Examples

| Monitoring Requirement | Component |
|---|---|
| VM CPU Utilization | Azure Monitor Metrics |
| VM Memory Utilization | AMA + DCR |
| Disk Performance | Azure Monitor Metrics / AMA + DCR |
| VM Start / Stop | Activity Log |
| Windows Login Events | Windows Security Event Logs + AMA |
| Linux Login Events | Linux Authentication Logs + AMA |
| Network Connectivity | Network Watcher |
| Azure Firewall Logs | Diagnostic Settings |
| Centralized Log Analysis | Log Analytics Workspace |
| High CPU Notification | Alerts + Action Groups |
| VM Performance Dashboard | VM Insights + Workbooks |

## 4. Infrastructure Monitoring Architecture

```mermaid
flowchart TD
    A["Infrastructure Resources<br/>VM | Storage | Network | Firewall"]

    A --> B["Data Collection"]

    B --> C["Azure Monitor Metrics"]
    B --> D["AMA + DCR"]
    B --> E["Diagnostic Settings"]
    B --> F["Activity Logs"]

    C --> G["Azure Monitor"]
    D --> G
    E --> G
    F --> G

    G --> H["Monitoring & Analysis"]

    H --> I["Metrics Explorer"]
    H --> J["Log Analytics + KQL"]
    H --> K["VM Insights"]
    H --> L["Workbooks"]

    I --> M["Azure Monitor Alerts"]
    J --> M
    K --> M

    M --> N["Action Groups"]
    N --> O["Email | SMS | Webhook | Automation"]
```

## 5. Real-World Scenario

**Scenario:** Production VM CPU utilization reaches 95%.

1. Azure Monitor collects the platform CPU metric.
2. Metric Alert evaluates the configured CPU threshold.
3. Alert gets triggered when the condition is met.
4. Action Group sends an email notification.
5. Engineer investigates the VM using Metrics and VM Insights.
6. Root cause is identified and resolved.

## 6. Interview One-Liner

"We use Azure Monitor Metrics, AMA, DCR, Log Analytics, VM Insights and Network Watcher to monitor infrastructure health, performance, availability and connectivity."

## 7. Microsoft Official Documentation

- [Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/overview)
- [Azure Monitor Agent](https://learn.microsoft.com/azure/azure-monitor/agents/agents-overview)
- [Data Collection Rules](https://learn.microsoft.com/azure/azure-monitor/data-collection/data-collection-rule-overview)
- [Log Analytics](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-overview)
- [VM Insights](https://learn.microsoft.com/azure/azure-monitor/vm/vminsights-overview)
- [Network Watcher](https://learn.microsoft.com/azure/network-watcher/network-watcher-overview)
- [Azure Monitor Alerts](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-overview)

---
**Learning Track:** Azure Infrastructure Monitoring | Beginner to Advanced

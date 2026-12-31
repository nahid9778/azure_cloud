
# Azure Infrastructure Monitoring

## 1. What is Infrastructure Monitoring?

### Hinglish Explanation
Infrastructure Monitoring ka matlab hai Azure infrastructure resources jaise Virtual Machines, CPU, Memory, Disk, Network aur Firewall ki health aur performance ko continuously monitor karna.

Iska main purpose infrastructure issues ko proactively identify karna hai, taaki production environment available aur stable rahe.

### English Definition
Infrastructure Monitoring is the process of continuously monitoring the health, availability, performance, and resource utilization of infrastructure components such as Virtual Machines, CPU, Memory, Disk, Network, and Firewalls.

---

## 2. Infrastructure Monitoring Components

| No. | Component | Hinglish Explanation | English Explanation | Real-World Example |
|---|---|---|---|---|
| 1 | Azure Monitor | Central monitoring service jo Azure resources ka metrics aur logs collect, analyze aur visualize karti hai. | A centralized service for collecting, analyzing, and visualizing monitoring telemetry. | Company ke 50 Azure VMs ko ek centralized platform se monitor karna. |
| 2 | Azure Monitor Metrics | Numerical performance data provide karta hai, jaise CPU, Network aur Disk utilization. | Collects numerical time-series data to monitor resource performance. | VM CPU utilization 90% tak pahunch gaya. |
| 3 | Activity Log | Azure resources par hone wali management activities record karta hai, jaise VM start, stop, create aur delete. | Records control-plane operations performed on Azure resources. | Production VM kis user ne stop ki, ye identify karna. |
| 4 | Log Analytics Workspace | Monitoring logs ko centrally store karta hai aur KQL se query aur analyze karne deta hai. | A centralized repository for storing and querying log data using KQL. | Multiple VMs ke performance logs ko KQL se analyze karna. |
| 5 | Azure Monitor Agent (AMA) | VM ke andar install hota hai aur guest OS se performance counters aur supported logs collect karta hai. | Collects guest OS telemetry and logs from virtual machines. | Windows VM ka memory utilization aur Event Logs collect karna. |
| 6 | Data Collection Rule (DCR) | Define karta hai ki kaunsa data collect hoga, kaise collect hoga aur kahan send hoga. | Defines data sources, collection settings, and destinations for monitoring data. | VM se CPU, Memory aur Disk counters collect karke LAW mein send karna. |
| 7 | Diagnostic Settings | Supported Azure resource logs aur metrics ko selected destination par export karta hai. | Routes supported resource logs and metrics to destinations such as Log Analytics, Storage, or Event Hubs. | Azure Firewall logs ko Log Analytics Workspace mein send karna. |
| 8 | VM Insights | VM ki performance, health aur supported process/dependency information analyze karne mein help karta hai. | Provides enhanced visibility into virtual machine performance and health. | VM ka CPU, Memory aur Disk bottleneck investigate karna. |
| 9 | Network Watcher | Azure networking issues jaise connectivity, routing aur NSG problems troubleshoot karta hai. | Provides tools to diagnose and troubleshoot Azure network connectivity and traffic. | VM-1 se VM-2 connectivity fail hone par IP Flow Verify use karna. |
| 10 | Azure Monitor Alerts | Configured monitoring conditions evaluate karke issue detect hone par alert generate karta hai. | Evaluates monitoring conditions and generates alerts when thresholds or criteria are met. | VM CPU 5 minutes tak 80% se above rehne par alert. |
| 11 | Action Groups | Alert trigger hone ke baad notification ya configured action perform karta hai. | Defines notifications and actions executed when an alert is triggered. | CPU alert ke baad DevOps team ko email bhejna. |
| 12 | Azure Monitor Workbooks | Metrics aur logs ko charts, graphs aur tables mein visualize karta hai. | Creates interactive monitoring reports and visualizations using metrics and logs. | 50 production VMs ka CPU aur memory dashboard banana. |

---

## 3. Infrastructure Monitoring Architecture

### High-Level Architecture

```mermaid
flowchart TD
    A[Azure Infrastructure]

    A --> B[Virtual Machines]
    A --> C[Azure Firewall]
    A --> D[Virtual Network]
    A --> E[Other Azure Resources]

    B --> F[Azure Monitor Agent]
    F --> G[Data Collection Rule]

    C --> H[Diagnostic Settings]
    D --> I[Network Monitoring]
    E --> J[Platform Metrics and Logs]

    G --> K[Log Analytics Workspace]
    H --> K
    I --> L[Azure Monitor]
    J --> L
    K --> L

    L --> M[Monitoring and Analysis]

    M --> N[Metrics Explorer]
    M --> O[Log Analytics and KQL]
    M --> P[VM Insights]
    M --> Q[Workbooks]

    M --> R[Azure Monitor Alerts]
    R --> S[Action Groups]
    S --> T[Email / SMS / Webhook / Automation]
```

### Architecture Explanation

1. **Azure Infrastructure:** Azure VMs, Firewall, Network aur other resources monitoring data generate karte hain.
2. **Azure Monitor Agent:** VM ke guest OS se configured performance counters aur logs collect karta hai.
3. **Data Collection Rule:** Agent ko batata hai ki kaunsa data collect karna hai aur destination kya hai.
4. **Diagnostic Settings:** Supported Azure resource logs ko Log Analytics ya other destinations par route karta hai.
5. **Log Analytics Workspace:** Collected logs ko centrally store karta hai.
6. **Azure Monitor:** Metrics aur logs ko analyze karne ke monitoring capabilities provide karta hai.
7. **Metrics Explorer / KQL:** Engineers performance data aur logs investigate karte hain.
8. **VM Insights / Workbooks:** Performance visualization aur troubleshooting mein help karte hain.
9. **Alerts:** Configured conditions match hone par alert generate hota hai.
10. **Action Groups:** Email, SMS, webhook ya configured automation action execute karte hain.

---

## 4. Infrastructure Monitoring – End-to-End Flow

### Example: VM CPU Utilization 95%

```mermaid
flowchart TD
    A[Azure VM Running]
    A --> B[CPU Utilization Increases]
    B --> C[Azure Monitor Collects CPU Metric]
    C --> D[Alert Condition Evaluated]
    D --> E{CPU Above 80%?}
    E -->|No| F[Continue Monitoring]
    E -->|Yes| G[Alert Triggered]
    G --> H[Action Group]
    H --> I[Email to DevOps Team]
    I --> J[Engineer Investigates]
    J --> K[Metrics Explorer and VM Insights]
    K --> L[Identify Root Cause]
    L --> M[Take Corrective Action]
```

### Step-by-Step Explanation

1. Production VM par high CPU utilization start hota hai.
2. Azure Monitor VM ka CPU metric collect karta hai.
3. Azure Monitor Alert configured threshold evaluate karta hai.
4. CPU condition meet hone par alert trigger hota hai.
5. Action Group DevOps team ko notification send karta hai.
6. Engineer Metrics Explorer mein CPU utilization check karta hai.
7. VM Insights se VM performance investigate karta hai.
8. Zarurat padne par Log Analytics mein KQL queries run karta hai.
9. Root cause identify karke corrective action leta hai.

---

## 5. Important KQL Queries

### A. CPU Utilization

```kusto
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Processor"
| where CounterName == "% Processor Time"
| where InstanceName == "_Total"
| summarize AvgCPU = avg(CounterValue)
    by Computer, bin(TimeGenerated, 5m)
| order by TimeGenerated desc
```

### B. Memory Utilization

```kusto
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Memory"
| where CounterName == "% Committed Bytes In Use"
| summarize AvgMemory = avg(CounterValue)
    by Computer, bin(TimeGenerated, 5m)
| order by TimeGenerated desc
```

### C. Disk Free Space

```kusto
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "LogicalDisk"
| where CounterName == "% Free Space"
| project TimeGenerated, Computer, InstanceName, CounterValue
| order by TimeGenerated desc
```

### D. VM Heartbeat

```kusto
Heartbeat
| where TimeGenerated > ago(24h)
| summarize LastHeartbeat = max(TimeGenerated) by Computer
| order by LastHeartbeat desc
```

---

## 6. Infrastructure Monitoring – Quick Revision

| Requirement | Azure Component |
|---|---|
| Centralized monitoring | Azure Monitor |
| VM CPU platform metric | Azure Monitor Metrics |
| Guest OS CPU / Memory | AMA + DCR |
| Store and query logs | Log Analytics Workspace |
| VM start / stop activity | Activity Log |
| Firewall resource logs | Diagnostic Settings |
| VM performance analysis | VM Insights |
| Network troubleshooting | Network Watcher |
| Threshold-based notification | Azure Monitor Alerts |
| Alert notification | Action Groups |
| Monitoring dashboard | Workbooks |

---

## 7. Real-World Enterprise Scenario

### Scenario: Production VM Performance Issue

Company ke paas 50 production Azure VMs hain. Ek VM ka CPU utilization continuously 95% ho raha hai.

**Monitoring Solution:**

- Azure Monitor: VM performance monitor karta hai.
- Metrics: CPU utilization data provide karta hai.
- AMA + DCR: Guest OS performance counters collect karte hain, where configured.
- Log Analytics Workspace: Guest OS logs aur performance data store karta hai.
- VM Insights: VM performance investigate karne mein help karta hai.
- Alerts: High CPU condition detect karta hai.
- Action Groups: DevOps team ko notification send karta hai.
- Workbooks: Overall VM performance visualize karta hai.

**Outcome:** Team high CPU issue detect karke root cause investigate kar sakti hai aur production downtime ka risk reduce kar sakti hai.

---

## 8. Interview Answer

**Question: How do you perform Infrastructure Monitoring in Azure?**

**Answer:**

In Azure, I use Azure Monitor as the centralized monitoring platform for infrastructure resources.

I monitor platform-level metrics such as CPU, network, and disk using Azure Monitor Metrics. For guest OS monitoring, I configure Azure Monitor Agent with Data Collection Rules to collect performance counters and supported logs.

I use Log Analytics Workspace for centralized log storage and KQL-based troubleshooting. For VM performance visibility, I use VM Insights, and for network troubleshooting, I use Network Watcher.

Finally, I configure Azure Monitor Alerts and Action Groups to notify the operations team when predefined monitoring conditions are met.

---

## 9. Important Microsoft Documentation

- [Azure Monitor Overview](https://learn.microsoft.com/en-us/azure/azure-monitor/overview)
- [Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-overview)
- [Data Collection Rules](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-rule-overview)
- [Log Analytics Workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-workspace-overview)
- [VM Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/vminsights-overview)
- [Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview)
- [Azure Monitor Alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

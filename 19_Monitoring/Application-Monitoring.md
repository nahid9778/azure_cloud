
# 💻 Azure Application Monitoring

> **Azure Monitor | Application Insights | APM | DevOps | Cloud Architect**

## 1. Overview

**Definition:** Application Monitoring means monitoring application performance, availability, errors, dependencies, and request behavior during runtime.

## 2. Application Monitoring Components

| No. | Component | Explanation | Real-World Example |
|:---:|---|---|---|
| 1 | **Application Insights** | Azure Monitor's Application Performance Monitoring (APM) capability for collecting and analyzing application telemetry. | Monitor API response time and application errors. |
| 2 | **Application Metrics** | Provides numerical measurements of application performance and behavior. | 500 requests per minute. |
| 3 | **Live Metrics** | Provides a near-real-time view of supported application telemetry. | Monitor live incoming requests and failures. |
| 4 | **Requests** | Tracks incoming application requests, response duration and result codes. | Login API takes 3 seconds to respond. |
| 5 | **Dependencies** | Tracks application calls to external services, databases and APIs when instrumented. | SQL Database query takes 4 seconds. |
| 6 | **Exceptions** | Captures application errors and exception details when instrumentation records them. | NullReferenceException in an application. |
| 7 | **Distributed Tracing** | Tracks a request across multiple services to identify delays and failures. | API → Payment Service → Database. |
| 8 | **Availability Tests** | Checks whether an application endpoint is reachable and responds as expected. | Website returns HTTP 200. |
| 9 | **Application Map** | Visualizes application components and their dependencies. | Visualize Web App → API → SQL Database. |
| 10 | **Log Analytics Workspace** | Provides centralized query and analysis capabilities for workspace-based application telemetry. | Query application exceptions using KQL. |
| 11 | **Smart Detection** | Identifies supported abnormal patterns in application telemetry. | Detect unusual increase in application failures. |
| 12 | **Application Alerts** | Generates alerts when configured application performance or failure conditions are met. | API failure rate exceeds 10%. |
| 13 | **Workbooks** | Visualizes application telemetry through interactive charts and reports. | Build API response time dashboard. |
| 14 | **Action Groups** | Defines notifications and automated actions when application alerts fire. | Notify DevOps team about application failures. |

## 3. Application Monitoring – Practical Examples

| Monitoring Requirement | Component |
|---|---|
| API Response Time | Requests |
| Database Query Delay | Dependencies |
| Application Errors | Exceptions |
| Microservices Request Flow | Distributed Tracing |
| Website Availability | Availability Tests |
| Application Architecture | Application Map |
| Live Request Monitoring | Live Metrics |
| Centralized Telemetry Analysis | Log Analytics Workspace |
| Application Anomaly Detection | Smart Detection |
| Application Failure Notification | Alerts + Action Groups |
| Application Performance Dashboard | Workbooks |

## 4. Application Monitoring Architecture

```mermaid
flowchart TD
    A["Application<br/>Web App | API | Microservices"]

    A --> B["Application Instrumentation"]

    B --> C["OpenTelemetry"]
    B --> D["Supported SDK / Auto-instrumentation"]

    C --> E["Application Insights"]
    D --> E

    E --> F["Application Telemetry"]

    F --> G["Requests"]
    F --> H["Dependencies"]
    F --> I["Exceptions"]
    F --> J["Traces & Metrics"]
    F --> K["Availability Tests"]

    G --> L["Analysis"]
    H --> L
    I --> L
    J --> L
    K --> L

    L --> M["Log Analytics + KQL"]
    L --> N["Application Map"]
    L --> O["Workbooks"]

    M --> P["Azure Monitor Alerts"]
    P --> Q["Action Groups"]

    Q --> R["Email | SMS | Webhook | ITSM"]
```

## 5. Real-World Scenario

**Scenario:** E-commerce application API takes 10 seconds to respond.

1. Customer sends a request to the application.
2. Application Insights records the request duration.
3. Distributed Tracing tracks the request across services.
4. Dependencies help identify database or external API delays.
5. Exceptions help identify application errors.
6. Engineers investigate the root cause.
7. Alerts notify the application support team when configured conditions are met.

## 6. Interview One-Liner

"We use Application Insights, OpenTelemetry, Requests, Dependencies, Exceptions, Distributed Tracing and Availability Tests to monitor application performance, errors, dependencies and user experience."

## 7. Microsoft Official Documentation

- [Application Insights Overview](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [Application Map](https://learn.microsoft.com/azure/azure-monitor/app/app-map)
- [Availability Tests](https://learn.microsoft.com/azure/azure-monitor/app/availability-overview)
- [OpenTelemetry for Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-enable)
- [Log Analytics](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-overview)
- [Azure Monitor Alerts](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-overview)

---
**Learning Track:** Azure Application Monitoring | Beginner to Advanced

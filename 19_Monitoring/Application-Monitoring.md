
# Azure Application Monitoring

## 1. What is Application Monitoring?

### Hinglish Explanation
Application Monitoring ka matlab hai application ki performance, availability, response time, errors aur dependencies ko continuously monitor karna.

Iska main purpose identify karna hai ki application properly work kar rahi hai ya nahi, users ko fast response mil raha hai ya nahi, aur application mein koi failure toh nahi aa raha.

### English Definition
Application Monitoring is the process of continuously monitoring an application's performance, availability, response time, errors, dependencies, and user experience to ensure reliable application delivery.

---

## 2. Application Monitoring Components

| No. | Component | Hinglish Explanation | English Explanation | Real-World Example |
|---|---|---|---|---|
| 1 | Application Insights | Azure ki APM service hai jo application requests, dependencies, exceptions aur performance telemetry collect karti hai. | An Application Performance Monitoring service that collects application telemetry for performance and troubleshooting. | E-commerce application ki login aur payment APIs monitor karna. |
| 2 | Application Metrics | Application ki numerical performance information provide karta hai, jaise request count, failure rate aur response time. | Numerical measurements used to evaluate application performance and reliability. | Application ko 5,000 requests per minute mil rahi hain. |
| 3 | Live Metrics | Application ki near real-time telemetry show karta hai, jisse current requests aur failures observe kar sakte hain. | Provides near real-time visibility into application telemetry and activity. | Production deployment ke baad live failures observe karna. |
| 4 | Requests | Application ko receive hone wali incoming requests ka duration aur response status track karta hai. | Tracks incoming requests, including duration and success or failure status. | Login API ne request ko 3 seconds mein process kiya. |
| 5 | Dependencies | Application jin external services ko call karti hai unki performance track karta hai. | Tracks calls made by an application to external services and components. | SQL Database query ko response dene mein 5 seconds lag rahe hain. |
| 6 | Exceptions | Application mein generate hone wale errors aur exceptions capture karta hai. | Captures application exceptions to help investigate failures. | Login API mein NullReferenceException generate hona. |
| 7 | Distributed Tracing | Ek request ko multiple microservices ke across end-to-end track karta hai. | Tracks requests across distributed services to identify latency and failures. | Frontend se Payment API aur SQL Database tak request trace karna. |
| 8 | Availability Tests | Configured application endpoints ko regularly check karta hai ki application accessible hai ya nahi. | Periodically tests application endpoints to evaluate availability and response behavior. | Website endpoint expected HTTP response return kar raha hai ya nahi. |
| 9 | Application Map | Application ke components aur unke beech dependencies ko visual form mein show karta hai. | Provides a visual representation of application components and their dependencies. | Web App, API aur SQL Database ke relationships visualize karna. |
| 10 | Log Analytics Workspace | Workspace-based Application Insights telemetry ko store aur KQL se query karne deta hai. | Provides centralized storage and KQL-based analysis for workspace-based application telemetry. | Last 24 hours ki application exceptions query karna. |
| 11 | Smart Detection | Supported telemetry patterns mein unusual behavior ya potential application issues identify karne mein help karta hai. | Analyzes supported telemetry patterns to identify abnormal behavior and potential issues. | Application failure rate mein unusual increase detect karna. |
| 12 | Application Alerts | Application performance aur reliability conditions evaluate karke alerts generate karta hai. | Evaluates application telemetry and generates alerts when configured conditions are met. | API failure rate configured threshold cross karna. |
| 13 | Azure Monitor Workbooks | Application metrics aur logs ko charts, tables aur graphs mein visualize karta hai. | Creates interactive reports and visualizations from application telemetry. | API response time aur failure rate dashboard banana. |
| 14 | Action Groups | Application alert trigger hone par notification ya configured action execute karta hai. | Defines notifications and actions executed when an application alert is triggered. | Payment API failure alert par DevOps team ko email bhejna. |

---

## 3. Application Monitoring Architecture

### High-Level Architecture

```mermaid
flowchart TD
    A[Users]
    A --> B[Web Application / Mobile Application]

    B --> C[Application Instrumentation]
    C --> D[Application Insights]

    D --> E[Requests]
    D --> F[Dependencies]
    D --> G[Exceptions]
    D --> H[Traces and Metrics]
    D --> I[Availability Tests]

    E --> J[Application Analysis]
    F --> J
    G --> J
    H --> J
    I --> J

    J --> K[Log Analytics Workspace]
    J --> L[Application Map]
    J --> M[Live Metrics]
    J --> N[Workbooks]

    K --> O[Azure Monitor Alerts]
    L --> O
    M --> O
    N --> O

    O --> P[Action Groups]
    P --> Q[Email / SMS / Webhook / Automation]
```

### Architecture Explanation

1. **Users:** Application ko requests send karte hain.
2. **Application:** Web App, API ya microservices user requests process karte hain.
3. **Application Instrumentation:** SDK, OpenTelemetry ya supported auto-instrumentation telemetry generate karne mein help karti hai.
4. **Application Insights:** Application telemetry collect aur analyze karta hai.
5. **Requests:** Incoming API requests ka duration aur response status record hota hai.
6. **Dependencies:** Database aur external API calls ka performance data collect hota hai.
7. **Exceptions:** Application errors aur exceptions capture hote hain.
8. **Distributed Tracing:** Multiple services ke across request execution track hota hai.
9. **Log Analytics Workspace:** Workspace-based telemetry centrally store hoti hai.
10. **Application Map / Workbooks:** Application performance aur dependencies visualize hote hain.
11. **Alerts:** Configured application conditions evaluate hoti hain.
12. **Action Groups:** Relevant team ko notification ya configured action execute hota hai.

---

## 4. Application Monitoring – End-to-End Flow

### Example: Payment API is Slow

```mermaid
flowchart TD
    A[User Initiates Payment]
    A --> B[Frontend Application]
    B --> C[Payment API]
    C --> D[Application Insights]

    D --> E[Request Telemetry]
    D --> F[Dependency Telemetry]
    D --> G[Exception Telemetry]
    D --> H[Distributed Trace]

    E --> I[Analyze API Response Time]
    F --> J[Analyze Database / External API]
    G --> K[Check Application Errors]
    H --> L[Trace Complete Request Flow]

    I --> M[Application Alert]
    J --> M
    K --> M
    L --> M

    M --> N[Action Group]
    N --> O[Notify DevOps Team]
    O --> P[Investigate Root Cause]
    P --> Q[Resolve Performance Issue]
```

### Step-by-Step Explanation

1. User payment request submit karta hai.
2. Frontend application Payment API ko call karti hai.
3. Application Insights request telemetry collect karta hai.
4. Requests telemetry API response time show karti hai.
5. Dependencies telemetry SQL Database ya external payment service ki latency show karti hai.
6. Distributed Tracing complete request flow track karta hai.
7. Exceptions telemetry application errors identify karne mein help karti hai.
8. Application Alert configured condition match hone par trigger hota hai.
9. Action Group DevOps team ko notification send karta hai.
10. Engineer root cause identify karke corrective action leta hai.

---

## 5. Important KQL Queries

### A. Application Requests

```kusto
AppRequests
| where TimeGenerated > ago(1h)
| summarize TotalRequests = count(),
            FailedRequests = countif(Success == false)
    by bin(TimeGenerated, 5m)
| order by TimeGenerated desc
```

### B. Application Exceptions

```kusto
AppExceptions
| where TimeGenerated > ago(24h)
| project TimeGenerated, AppRoleName, ProblemId, ExceptionType, OuterMessage
| order by TimeGenerated desc
```

### C. Application Dependencies

```kusto
AppDependencies
| where TimeGenerated > ago(1h)
| summarize AvgDuration = avg(DurationMs),
            FailedCalls = countif(Success == false)
    by Target, Name
| order by AvgDuration desc
```

### D. Slow Application Requests

```kusto
AppRequests
| where TimeGenerated > ago(1h)
| where DurationMs > 3000
| project TimeGenerated, Name, DurationMs, ResultCode, Success
| order by DurationMs desc
```

---

## 6. Application Monitoring – Quick Revision

| Requirement | Azure Component |
|---|---|
| Application performance monitoring | Application Insights |
| Incoming API request monitoring | Requests |
| External API / Database monitoring | Dependencies |
| Application error monitoring | Exceptions |
| End-to-end microservices tracking | Distributed Tracing |
| Near real-time telemetry | Live Metrics |
| Application availability | Availability Tests |
| Application architecture visualization | Application Map |
| Centralized telemetry analysis | Log Analytics Workspace |
| Unusual telemetry patterns | Smart Detection |
| Application issue notification | Application Alerts |
| Application dashboard | Workbooks |
| Alert notification | Action Groups |

---

## 7. Real-World Enterprise Scenario

### Scenario: E-commerce Payment Application

Company ki e-commerce application mein following components hain:

- Frontend Web Application
- Order API
- Payment API
- SQL Database
- External Payment Gateway

User payment initiate karta hai, lekin payment process hone mein 10 seconds lag rahe hain.

**Monitoring Solution:**

- Application Insights: Application telemetry collect karta hai.
- Requests: Payment API ka response time show karta hai.
- Dependencies: Database aur Payment Gateway calls analyze karta hai.
- Exceptions: Application errors identify karta hai.
- Distributed Tracing: Complete request flow track karta hai.
- Application Map: Application components aur dependencies visualize karta hai.
- Alerts: Configured slow-response ya failure condition detect karta hai.
- Action Groups: DevOps team ko notify karta hai.
- Workbooks: Application performance dashboard show karta hai.

**Outcome:** Engineering team identify kar sakti hai ki delay Payment API, SQL Database ya external Payment Gateway mein hai.

---

## 8. Interview Answer

**Question: How do you perform Application Monitoring in Azure?**

**Answer:**

In Azure, I use Application Insights as the primary Application Performance Monitoring service.

I configure application instrumentation using supported SDKs, OpenTelemetry, or auto-instrumentation to collect telemetry such as requests, dependencies, exceptions, traces, and metrics.

I use distributed tracing to follow requests across microservices and Application Map to visualize application components and dependencies.

I also configure availability tests to monitor endpoint availability and use Log Analytics Workspace with KQL for deeper troubleshooting of workspace-based telemetry.

Finally, I configure Azure Monitor Alerts and Action Groups to notify the application and DevOps teams when performance or reliability conditions are met.

---

## 9. Important Microsoft Documentation

- [Application Insights Overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
- [Application Insights OpenTelemetry](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable)
- [Application Map](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-map)
- [Availability Tests](https://learn.microsoft.com/en-us/azure/azure-monitor/app/availability-overview)
- [Distributed Tracing](https://learn.microsoft.com/en-us/azure/azure-monitor/app/distributed-tracing)
- [Log Analytics Overview](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview)
- [Azure Monitor Alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

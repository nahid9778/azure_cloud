![alt text](image.png)

Component	1.5 Line Explanation + Example
1. Azure Monitor	Infrastructure resources ki health aur performance monitor karta hai. Example: 50 Azure VMs ka CPU aur availability monitor karna.
2. Azure Monitor Metrics	Numerical performance data collect aur display karta hai. Example: VM CPU 85%, Network In 500 MB.
3. Activity Log	Azure resources par hone wale administrative operations track karta hai. Example: VM start, stop, create, delete.
4. Log Analytics Workspace	Infrastructure logs ko centrally store aur KQL se analyze karta hai. Example: 20 VMs ke error logs ek jagah query karna.
5. Azure Monitor Agent (AMA)	VM ke guest OS se performance counters aur logs collect karta hai. Example: Windows VM ka memory aur CPU counter collect karna.
6. Data Collection Rule (DCR)	Define karta hai ki VM se kaunsa data collect karna hai aur kahan send karna hai. Example: CPU, memory aur disk counters LAW mein bhejna.
7. Diagnostic Settings	Azure resources ke supported logs aur metrics ko monitoring destination par send karta hai. Example: Azure Firewall logs LAW mein bhejna.
8. VM Insights	VM ki performance, health, processes aur dependencies monitor karta hai. Example: VM disk performance aur CPU utilization check karna.
9. Network Watcher	Azure network connectivity aur network traffic troubleshoot karne mein help karta hai. Example: Do VMs ke beech connectivity issue troubleshoot karna.
10. Azure Monitor Alerts	Infrastructure performance ya resource conditions abnormal hone par alert generate karta hai. Example: CPU 80% se upar hone par alert.
11. Action Groups	Alert trigger hone par notification aur automated response define karta hai. Example: High CPU alert par engineer ko email bhejna.
12. Workbooks	Infrastructure metrics aur logs ko charts aur tables mein visualize karta hai. Example: 100 VMs ka CPU aur disk usage dashboard.
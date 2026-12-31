Component	1.5 Line Explanation + Example
1. Application Insights	Application Performance Monitoring (APM) service hai jo application ke runtime behavior ko monitor karta hai. Example: API response time aur application errors check karna.
2. Application Metrics	Application performance ke numerical measurements provide karta hai. Example: Request rate 500 requests/minute aur failure rate 5%.
3. Live Metrics	Application ki near-real-time telemetry activity observe karne mein help karta hai. Example: Live incoming requests aur failed requests dekhna.
4. Application Requests	Application ko receive hone wali HTTP requests aur unka response time track karta hai. Example: Login API ko response dene mein 3 seconds lagna.
5. Dependencies	Application jis external service, database ya API par depend karti hai, uski performance track karta hai. Example: SQL Database query slow hona.
6. Exceptions	Application ke andar generate hone wale errors aur exceptions track karta hai. Example: NullReferenceException ya unhandled application error.
7. Distributed Tracing	Multiple microservices ke beech ek request ka complete execution flow trace karta hai. Example: API → Payment Service → Database mein delay identify karna.
8. Availability Tests	Application ya website URL ko test locations se check karke availability verify karta hai. Example: Website HTTP 200 response de rahi hai ya nahi.
9. Application Map	Application aur uski dependencies ke relationships ko visual form mein show karta hai. Example: Web App se SQL Database tak dependency visualize karna.
10. Log Analytics Workspace	Application telemetry ko centrally query aur analyze karne ke liye workspace provide karta hai. Example: Last 24 hours ke application exceptions KQL se find karna.
11. Smart Detection	Supported application telemetry mein unusual patterns aur anomalies identify karne mein help karta hai. Example: Application failure rate mein unexpected increase detect karna.
12. Application Alerts	Application errors, response time ya availability conditions par alerts generate karta hai. Example: Failed requests 10% se zyada hone par alert.
13. Workbooks	Application performance data ko visual dashboards aur reports mein display karta hai. Example: API response time aur failure rate dashboard.
14. Action Groups	Application alert trigger hone par responsible team ko notification ya automated action bhejta hai. Example: API failure par DevOps team ko email bhejna.

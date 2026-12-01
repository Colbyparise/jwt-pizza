# Incident: 2026-12-01 10:49:00

## Summary




Between the hour of 10:20 and 11:20 on 12/1/2026, the JWT Pizza site experienced error rate increases, and order failures. The event was triggered by a increase error rate at 10:49:00. The dashboards order error panel was at 100% during the incident. The reason for the error was chaos monkey which prevented the ordering of pizzas. 

The event was detected by the grafana alerting system. The specific error that went off was the error rate alert. The team started working on the event by using developer tools on the live site to see the reason for a failure in ordering pizzas. 


## Detection


This incident was detected when the Grafana error rate alert was triggered and the JWT pizza dev ops were paged.

Next, Colby was paged directly so that he would be able notified of the error. Adding alerting to the pizza ordering graph has been suggested to allow users to identify the cause of the error quicker. 


## Impact


For 2 hours and 21 minutes  between 10:30 MST and 12:51 MST on 12/1/2026, all our users experienced this incident. 

This incident affected 150 customers 100% of users who were attempting to order pizza in this time period. 
3 incident tickets were sent out during this time to report the issue.


## Timeline



All times are UTC.
2026-12-01 17:30:00: Approximate incident start time
17:50:00: The dashboard showed order errors near 100% during portions of subsequent traffic activity. The first grafana notification was sent out.
18:38:00: A second dashboard alert was sent out to the team.
19:25:00: A third dashboard alert was sent out to the team.
19:45:00: Team started investigation of the reported errors. The application's failed-order response was inspected.
19:51:00: Confirmed that a pizza order succeeded, establishing verified recovery at 12:51 MST.
20:00:00: verified that pizza orders were behaving as expected. 


## Response



After receiving a page at 10:49, Colby was not available until around 12:15 to check the Grafana Dashboard. Second and third alerts were sent before 12:30 but It was not until then that an investigation of the error took place. 


## Root cause

The cause of this failure was an intentional chaos injection into the external pizza factory. 

## Resolution

The factory support endpoint was accessed through the recovery link supplied by the failed-order response. It reported No chaos currently executing. A fresh one-pizza order then succeeded at 12:51 MST, and the incident was considered resolved at that verified recovery time.

## Prevention

In the futures measures should be made to detecting dependency failures promptly, maintaining diagnostic traffic, and making recovery instructions available. No application-code, alert-rule, credential, or infrastructure changes are currently made. 

## Action items

Preserve relevant logs, the successful-order evidence, and Grafana notification history
Review production filters and validate order-error, latency, and missing-traffic alerts.
Document the investigation queries, timezone checks, factory recovery workflow, and successful-order verification in a playbook.

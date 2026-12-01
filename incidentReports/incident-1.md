# Incident: 2026-12-01 18-57-50

## Summary
Between the time of 18:57 UTC and 19:10 UTC on 12-1-26, a pizza diner encountered not being able to place an order for pizza. The event was triggered by a pizza factory error at 18:57 UTC. The change caused pizza orders to not be fulfilled and return an error on our end.

The event was detected by Grafana which sent out an alert to those oncall. The team started working on the event by looking through source code and error logs from the factory. This major incident affected 100% of users.


## Detection
This incident was detected when the HTTP alert from Error Logs was triggered and Ashton was paged.

An automatic system to alert the pizza factory of fulfillment errors will be set up by Ashton so that way such errors can be resolved without human interaction.

## Impact
For ~13 minutes between 18:57 UTC and 19:10 UTC on 12/1/26, approximately all of JWT Pizza customers experienced not being able to place pizza orders.

This incident affected 1 pizza diner (100% of users using the service at the time), who experienced pizza orders not being fulfilled.

No social media reports or tickets were submitted, however, action was taken once errors started pouring in.

## Timeline
All times are UTC.
- _18:57_ - First failed fulfilment from pizza factory.
- _18:58_ - Alert is triggered and forwarded to oncall engineers email.
- _19:00_ - Oncall engineer sees email, begins to look through code and error logs on the backend.
- _19:03_ - Oncall engineer parsing through pizza factory logs, notices large amount of errors pooling in there.
- _19:05_ - Engineer finds error requests in Grafana factory logs, working on parsing through the body of the error
- _19:07_ - Engineer clicks on a link in the body of the error, which leads to a page where the factory issue was said to be resolved.
- _19:10_ - Users are able to order pizzas again.
- _19:15_ - All systems are stable, alert is resolved, and pizza orders are being fulfilled by the pizza factory.


## Response
After receiving an alerting error email at 19:00 UTC, Ashton came online at that same time in Grafana, where the error was alerted from.

This engineer has been working on the JWT Pizza service for the past few months, so he was able to work through the issue.


## Root cause
An error with a message containing 'chaos monkey' caused pizza orders to not be fulfilled on our side. Chaos monkey message popped up from starting the chaos testing on 11/30/26. We were only able to detect the error, but not automatically resolve.

The pizza factory returned the chaos monkey message.

## Resolution
By parsing through the error requests in our pizza factory logs, we were able to identify a link that reported the error to the factory and resolve the issue.

By looking through the pizza factory logs, we were able to identify the source of the issue and narrow it down to the error coming from the factory side.

## Prevention
No other incidents have had the same root cause as this one.


## Action items
1. Automatically informing the pizza factory of future errors on their end. Ashton, by Dec 9, Github issue
2. Keeping a log of incidents such as this one and writing up documentation on how to fix it. This will help prevent future issues from ocurring and faster responses on similar/same issues. Ashton, by Dec 9, docs issue.


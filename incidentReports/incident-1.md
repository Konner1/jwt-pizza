# Incident: 2026-12-01 17:37:01

## Summary

Between 17:37 and 18:20 UTC on 2026-12-01 (10:37 to 11:20 AM), every pizza order placed through JWT Pizza Service failed with a 500 error. The pizza factory, an external service the JWT Pizza Service depends on, began rejecting every order with the message "chaos monkey" after chaos was initiated from the factory vendor account. This was a high severity incident for ordering: for about 43 minutes no orders were fulfilled. The incident ended when the factory's chaos testing link from the error log was clicked and the chaos test mode went back to false.

## Detection

The incident was detected by Grafana alerts, delivered by email through Grafana IRM (on-call) to Konner:

- **Pizza order failures** and **Service errors** fired at about 17:38 UTC, roughly 1 minute after the first failed order.
- **No pizzas selling** fired at about 17:44 UTC, once sales stopped completely.

Detection was fast (about 1 minute). To cut it further, the alerts could page by phone push instead of only email, and the pending period could be shortened from 1 minute.

## Impact

For about 43 minutes, between 17:37 UTC and 18:20 UTC on 12/01/26, every order request failed. Roughly 480 failed factory requests were logged in that period. Customers would have seen "Failed to fulfill order at factory" and received no pizza. Only simulated traffic was affected, and no support tickets were raised.

## Timeline

All times are UTC.

- _17:37_ - First failed order. The last successful factory request was at 17:36.
- _17:38_ - **Pizza order failures** and **Service errors** alerts fire and the email notification is sent.
- _17:44_ - **No pizzas selling** alert fires.
- _17:51_ - I saw the alerts and acknowledges them in Grafana IRM.
- _17:58_ - I searched the error logs for the alert time and finds the factory error with the message "chaos monkey" and a report link.
- _18:17_ - I opened the report link from the log.
- _18:20_ - First successful order after the fix.
- _18:25_ - Alerts returned to Normal and are resolved.

## Response

I received the alert email, opened the alerts in Grafana IRM and acknowledged them. They then went to the Grafana logs, looked at the entries matching the time of the first alert, and found the failed factory request. The log entry showed the factory's reply ("chaos monkey") and a report link. Then I  followed that link and took screenshots of the alerts, logs and recovery along the way.

There were no delays or escalations. 

## Root cause

The pizza factory rejected all order requests after chaos was initiated from the factory vendor account. JWT Pizza Service saved each order, forwarded it to the factory, received the rejection, and returned a 500 error to the user. This was a failure in an external dependency, not a bug in the JWT Pizza Service code, so I didn't change any code.

## Resolution

The factory's rejection reply included a report link, which JWT Pizza Service passes back to the user as `followLinkToEndChaos`. Following that link ended the chaos. Recovery was confirmed three ways: the order script returned to 200 responses (first success 18:20 UTC), the failures metric dropped to 0 and sales resumed, and all alert rules returned to Normal.

Mitigation was quick because the alerts pointed at the time of the failure and the error log contained the fix. It could be faster if the fix link were included in the alert itself, saving the log search.

## Prevention

No earlier incidents with this root cause were recorded for this service. The same class of failure applies to any external dependency (the factory could also fail by slowing down or timing out), so alerts on dependency errors and latency matter.

## Action items

1. Add the factory report link and a short "check factory logs" runbook note to the alert annotations, so the fix is visible in the page itself.
2. Add a dashboard panel counting factory errors (type="factory", level="error") next to the order failure panel.
3. Add phone push notifications to the on-call notification rules, since email is easy to miss.
4. Consider alerting on the ratio of failed to total orders, rather than only a count.

## Changes made

Changes made to alerting for this deliverable, before the incident:

- Added an on-call integration (JWT Pizza), contact point (JWT Pizza OnCall) and escalation chain (JWT Pizza Escalation) in Grafana IRM.
- Added alert rules: **Pizza order failures** (failed orders above 3 per minute), **Slow pizza orders** (order time above 1000 ms), **No pizzas selling** (no sales in 5 minutes) and **Service errors** (more than 3 factory or exception error logs in 5 minutes).
- Set the default and important on-call notification rules to Email.

No changes were made after the incident, and no JWT Pizza code was changed.

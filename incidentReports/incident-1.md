# Incident: 2026-12-03 13-09-35 America/Denver

## Summary

On December 3, 2026, a scheduled chaos event at the JWT Pizza Factory caused at least one pizza order to fail with a server error. The failure was detected by the JWT Pizza order-failure alert in Grafana, which paged the on-call responder through Grafana OnCall. The responder followed the factory support link included in the failed order response to end the chaos and resolved the alert. Grafana recorded the alert as resolved at 13:14 America/Denver, about five minutes after it was registered. The confirmed scope is at least one failed order; the total number of affected orders and customers was not measured. No JWT Pizza application code was changed.

## Detection

The incident was detected when an attempted pizza order failed. The order API returned `Failed to fulfill order at factory` and included a factory support link. Grafana also registered the `JWT Pizza order failures` alert at 13:09:35 America/Denver and delivered a mobile push notification at 13:09:37. The alert was acknowledged at 13:10:31.

The alert reduced detection and response time by notifying the on-call responder automatically. To improve detection further, retain timestamps and counts for failed orders and include a dashboard panel showing the affected request rate, so the start and scope of the impact can be measured accurately.

## Impact

At least one attempted pizza order failed because the Pizza Factory was experiencing the scheduled chaos event. The response indicated that the factory could not fulfill the order. The available evidence does not establish how many orders or customers were affected, whether any orders were retried successfully, or whether support cases were submitted. The failure lasted until the factory chaos was ended; Grafana marked the alert resolved at 13:14 America/Denver.

## Timeline

All times are America/Denver on December 3, 2026.

- _Time not recorded_ — A pizza order failed at the factory during the scheduled chaos event. The order API returned an error response with a factory support link.
- _13:09:35_ — Grafana registered the `JWT Pizza order failures` alert group.
- _13:09:36_ — The `JWT Pizza` on-call escalation step was triggered.
- _13:09:37_ — Grafana OnCall successfully delivered a mobile push notification.
- _13:10:31_ — The on-call responder acknowledged the alert.
- _Time not recorded_ — The responder opened the factory support link from the failed order response and ended the chaos event.
- _13:14:00_ — The alert group was marked resolved in Grafana. This was 4 minutes 25 seconds after the alert group was registered.

## Response

The on-call responder was Fernando Messer. After the order failed, he inspected the order API response, followed the factory support link, and ended the chaos event. Grafana OnCall delivered a mobile notification at 13:09:37, and the alert was acknowledged at 13:10:31. The alert group was resolved at 13:14. No response delays or access obstacles were recorded.

## Root cause

The JWT Pizza Factory's scheduled chaos event caused the factory to fail to fulfill an order. The JWT Pizza service reported the factory failure to the client. This was an intentional failure exercise, not a defect in the JWT Pizza application code.

## Resolution

The responder followed the support link supplied in the failed order response to end the factory chaos event. The order-failure alert subsequently returned to a resolved state, which Grafana recorded at 13:14 America/Denver. No JWT Pizza code change was required.

## Prevention

The order-failure alert and OnCall escalation were in place and successfully notified the on-call responder. For future exercises, capture the first failed-request timestamp and total failed-order count, and verify the service recovers after the factory chaos is ended. Keep the support link from the failed order response available during the response so the documented recovery action is easy to find.

## Action items

1. **Record incident start time and failure count** — Owner: JWT Pizza DevOps (Fernando). Complete during the next chaos exercise by capturing the first failed request and total failed orders in the incident notes.
2. **Verify recovery after ending factory chaos** — Owner: JWT Pizza DevOps (Fernando). During the next exercise, submit a test order after using the factory support link and record whether it succeeds.
3. **Keep the Grafana alert and OnCall route active during exercises** — Owner: JWT Pizza DevOps (Fernando). Confirm the `JWT Pizza order failures` alert routes to the `JWT Pizza` escalation chain before each scheduled test.
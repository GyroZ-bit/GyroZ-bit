# Beacon Crisis Call Desk

Hackathon team prototype for a supervisor who must sort incoming reports, recognize duplicates, and keep track of residents who still need follow-up.

![Beacon crisis desk with a map, incoming reports and responder controls](live-desk.jpg)

## Demo result

In the scripted Eaton Fire replay, Beacon groups **115 incoming reports into 7 incidents**. A supervisor can review priority reasons, inspect new information, and confirm a simulated response. A separate outreach flow tracks unanswered check-ins through retry, emergency-contact escalation, and an in-person follow-up list.

The counts describe a scripted replay with fictional households and responders. Response decisions in the prototype require human confirmation.

## My contribution

I implemented backend call intake and triage, including incident matching, priority reasons, the structured intake API, and staffing and responder recommendations used by the dashboard. This was a team project.

**Stack** · Python, React, TypeScript, MapLibre

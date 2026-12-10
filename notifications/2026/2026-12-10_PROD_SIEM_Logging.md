Hi @channel, your attention is needed!

## What is happening?

CHG0084009 - CSBC - MCS GOLDDR - Enable full ingress router logging directly to CSBC SIEM
CHG0084022 - CSBC - MCS GOLD - Enable full ingress router logging directly to CSBC SIEM
CHG0084023 - CSBC - MCS SILVER - Enable full ingress router logging directly to CSBC SIEM

Forward cluster ingress router logs to the CSBC Cybersecurity SIEM solution on SILVER, GOLD and GOLDDR.

## When?

For each change, it starts at 9:00 AM and finishes before 5:00 PM the same day.

GOLDDR - Tuesday Dec 15th
GOLD - Wednesday Dec 16th
SILVER - Thursday Dec 17th

## Will there be an impact on the Platform apps?

No impact to applications. Ingress services will remain highly available but the router pod restarts may manifest in some temporary appplication responses via HTTP/HTTPS during the change.

## Do I need to do anything?

No

*Check the MS Teams Openshift-alerts channel for the announcement of when the change is complete and check the health of your app.*

## Where do I get help if my app doesn't work after the change is complete?

Each Platform application has an assigned DevOps Specialist within the Ministry so contact them first. If you don't know who your assigned DevOps Specialist, check with the app's Product Owner.

The DevOps Specialist will troubleshoot the issue with the app and if they need help, they will reach out to the Platform Services Team and the Developer Community in MS Teams.

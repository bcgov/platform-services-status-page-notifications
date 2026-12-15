Hi @channel, your attention is needed!

## What is happening?

CHG0084097 - CSBC MCS SILVER - Switch API and Wildcard TLS cert to SwissSign CA
CHG0084108 - CSBC MCS Emerald - Switch API and Wildcard TLS cert to SwissSign CA
CHG0084109 - CSBC MCS Gold - Switch API and Wildcard TLS cert to SwissSign CA
CHG0084110 - CSBC MCS GoldDR - Switch API and Wildcard TLS cert to SwissSign CA

Per TIB Number: [KB0036057](https://ociomysc.service-now.com/sp?id=kb_article&table=u_kb_template_technical_information_bulletin&sys_id=3326374b93749f18c56bfedcdd03d6d6&view=ess) D-2026-053 - Action required: all TLS certificates must be replaced with certificates from the new provider by January 9, 2027

The certificates used by the API and OpenShift Router for wildcart *.apps need to be replaced before the current ones are revoked.

This change will also switch us from using manually created and renewed certificate to using Cert Manager and Horizon Issuer to automate certificate management for these certificates.

## When?

Silver and Emerald will be done Tue Jan 5th at 6am
Gold will be done Wed Jan 6th at 6am
GoldDR will be done Thur Jan 7th at 6am

## Will there be an impact on the Platform apps?

There may be a short period (30-60s) where the API doesn't respond as it switches between certificates. Well designed apps should gracefully retry.

Long lived HTTP connections through the OpenShift Router may be terminated as the router pods are restarted one at a time.

Per the advice from "Operation Zurich", we will also be including the cross signed "SwissSign RSA TLS Root CA 2022 - 1" intermediate certificate to ensure backwards compatibility with older CA root stores. They recommend ensuring any tooling or client apps be updated to one that has the self signed "SwissSign RSA TLS Root CA 2022 - 1" in its root store.

## Do I need to do anything?

No action is required.

*Check the MS Teams Openshift-alerts channel for the announcement of when the change is complete and check the health of your app.*

## Where do I get help if my app doesn't work after the change is complete?

Each Platform application has an assigned DevOps Specialist within the Ministry so contact them first. If you don't know who your assigned DevOps Specialist, check with the app's Product Owner.

The DevOps Specialist will troubleshoot the issue with the app and if they need help, they will reach out to the Platform Services Team and the Developer Community in MS Teams.

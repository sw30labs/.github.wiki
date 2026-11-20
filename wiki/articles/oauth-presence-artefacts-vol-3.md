---
id: oauth-presence-artefacts-vol-3
title: From Article to Artefacts Vol 3 — OAuth Can Prove Who Your Agent Works For. It Can't Prove Where That Person Is Standing.
tags: [security, compliance, oscal, zero-trust]
category: oscal-compliance
published: 2026-07-28
created: 2026-11-20
updated: 2026-11-20
freshness: fresh
source_file: from-article-artefacts-vol-3-oauth-presence-geigc.md
---

# From Article to Artefacts Vol 3 — OAuth Can Prove Who Your Agent Works For. It Can't Prove Where That Person Is Standing.

## Summary
Volume 3 of the "From Article to Artefacts" series: the long-form LinkedIn edition of the OAuth presence-gap argument, closing with working artefacts. Delegated agents carry the user's identity but not the user's location, so location-aware controls evaluate the agent's datacenter while regulated data (EO 14117 / DOJ Data Security Program, CISA security requirements) renders on a screen no one geofences. The article encodes the CISA requirements as an unofficial OSCAL catalog plus a presence-propagation overlay and points to the oscal-presence-gate PoC.

## Key claims
- Identity propagates through delegation (OBO, RFC 8693 token exchange, the `act` claim); presence does not, so presence dies at the first hop. [^src:articles-published §oauth-presence-artefacts-vol-3]
- Three stacked failures: time (tokens outlive geography), place (the gate geolocates the agent's cloud region, not the human), and the last screen (rendering surfaces such as Slack, email, and dashboards sit outside the control estate). [^src:articles-published §oauth-presence-artefacts-vol-3]
- The human-or-system classifier by token type answers the wrong question for delegated traffic; blanket agent-tier exemptions then quietly retire the control. [^src:articles-published §oauth-presence-artefacts-vol-3]
- Five fixes: presence as an attested short-lived claim, gate task initiation and result delivery, shorten delegation for covered scopes, reclassify by whether covered data can reach a human, and log the full delegation chain with a correlation ID. [^src:articles-published §oauth-presence-artefacts-vol-3]
- The control ships as code: an unofficial OSCAL catalog of the CISA requirements and a presence overlay, enforced by the oscal-presence-gate PoC. [^src:oscal-presence-gate]

## Related
- [[oscal-presence-gate]]
- [[oauth-agent-identity-presence-gap]] — the shorter companion edition of the same argument
- [[from-article-to-artefacts-vol-2-when]]
- [[oscal-compliance]]
- [[timeline|Articles Timeline]]

## Sources
[^src:articles-published]: raw/articles-published.stub.md
[^src:oscal-presence-gate]: raw/oscal-presence-gate.stub.md

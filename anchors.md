# Public MOLE Anchors

This page lists publicly reachable Anchor deployments and how to obtain
Endorsements from them. An Anchor grants Endorsements to Clients based on its
own trust relationship with the Client.

Configuration discovery is still being defined in the MOLE drafts. Until it is
specified, the configuration URL below is operator-published information and
may change. Check with the operator before relying on a deployment for
interoperability testing.

Entries are kept in alphabetical order by Anchor name. To add or update an
entry, follow [CONTRIBUTING.md](CONTRIBUTING.md).

## Listed Anchors

### Cloudflare Research (No-check)

- **Operator:** Cloudflare Research
- **Configuration URL:** https://mole-anchor-nocheck.research.cloudflare.com/.well-known/private-token-issuer-directory
- **Draft version:** draft-authors-mole-vole-ihat-latest, draft-jms-mole-protocols-latest, draft-jms-mole-http-transport-latest
- **Backing implementation:** [guac](https://github.com/cloudflareresearch/guac)
- **Endorsement types:** VOLE-IHAT (`0x7014`, `FAEST-EM-128F-UOV-IP`), daily UTC issuance epoch (`mole-anchor-v1-<YYYY-MM-DD>T00:00Z`).
- **How to obtain endorsements:** Open grant endpoint with no eligibility check (rate-limited to 10 grants per minute per IP or `/64` IPv6 prefix). Intended for testing and automated clients. See https://mole.research.cloudflare.com.
- **Notes / contact:** Experimental demo deployment. Contact ask-research@cloudflare.com or `#mole-interop` on IETF Slack.
- **Last verified:** 2026-12

### Cloudflare Research (Turnstile)

- **Operator:** Cloudflare Research
- **Configuration URL:** https://mole-anchor-turnstile.research.cloudflare.com/.well-known/private-token-issuer-directory
- **Draft version:** draft-authors-mole-vole-ihat-latest, draft-jms-mole-protocols-latest, draft-jms-mole-http-transport-latest
- **Backing implementation:** [guac](https://github.com/cloudflareresearch/guac)
- **Endorsement types:** VOLE-IHAT (`0x7014`, `FAEST-EM-128F-UOV-IP`), daily UTC issuance epoch (`mole-anchor-v1-<YYYY-MM-DD>T00:00Z`).
- **How to obtain endorsements:** CAPTCHA-gated via Cloudflare Turnstile (`Cf-Turnstile-Response` header, or the advertised `authorization-uri` for native/CLI clients). See https://mole.research.cloudflare.com.
- **Notes / contact:** Experimental demo deployment. Contact ask-research@cloudflare.com or `#mole-interop` on IETF Slack.
- **Last verified:** 2026-12

### World IdP

- **Operator:** Tools for Humanity
- **Configuration URL:** https://auth.world.org/api/v1/mole/anchor-configuration
- **Draft version:** draft-jms-mole-protocols-01, draft-jms-mole-http-transport-01
- **Backing implementation:** Not public
- **Endorsement types:** EC-IHAT (`P256-SHA256`), issuance epoch `2026-12`. The epoch changes each UTC month.
- **How to obtain endorsements:** Account required. The grant endpoint accepts a World IdP browser session or an OAuth access token with the `world-id:mole` scope, and its protected resource metadata names the authorization server. Each account has a daily budget. See https://auth.world.org/docs/guides/mole.
- **Notes / contact:** Production deployment. Contact auth@toolsforhumanity.com.
- **Last verified:** 2026-12

## Entry format

Add each Anchor as a level-three heading followed by a bullet list with these
fields:

- **Operator**: The organization or individual operating the Anchor.
- **Configuration URL**: Stable HTTPS URL for the Anchor configuration, including
  the `grant-uri` where applicable.
- **Draft version**: The draft or drafts the deployment implements.
- **Backing implementation**: The implementation named in
  [implementations.md](implementations.md), if public.
- **Endorsement types**: The Endorsement types and epochs the Anchor issues.
- **How to obtain endorsements**: The grant policy, for example open,
  account required, invite-only, or CAPTCHA-gated, with a link to operator
  documentation.
- **Notes / contact**: Any deployment details and a public contact.
- **Last verified**: The month the entry was last checked, in `YYYY-MM` form.

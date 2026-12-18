# Public MOLE Moderators

This page lists publicly reachable Moderator deployments and how to connect to
them. A Moderator consumes Endorsement redemptions and Credential presentations
from Clients and issues Credentials according to its access policy.

Configuration discovery is still being defined in the MOLE drafts. Until it is
specified, the configuration URL below is operator-published information and
may change. Check with the operator before relying on a deployment for
interoperability testing.

Entries are kept in alphabetical order by Moderator name. To add or update an
entry, follow [CONTRIBUTING.md](CONTRIBUTING.md).

## Listed Moderators

### Cloudflare Research

- **Operator:** Cloudflare Research
- **Configuration URL:** https://mole-moderator.research.cloudflare.com/.well-known/mole-moderator-configuration
- **Draft version:** draft-authors-mole-vole-ihat-latest, draft-authors-mole-vole-act-latest, draft-jms-mole-protocols-latest, draft-jms-mole-http-transport-latest
- **Backing implementation:** [guac](https://github.com/cloudflareresearch/guac)
- **Endorsements accepted:** VOLE-IHAT (`0x7014`, `FAEST-EM-128F-UOV-IP`), Anchor Set size 3, accepting today's and yesterday's UTC issuance epochs (presentation limit 2).
- **Credential types:** VOLE-ACT (`0x7015`, `FAEST-EM-128F-UOV-IP`), initial balance 24 credits, weekly key rotation (30-day validity).
- **How to connect / deployment notes:** Interactive demo shop and browser client at https://mole.research.cloudflare.com (search spends 1 credit; checkout refunds 20 credits); public test counter at https://mole-moderator.research.cloudflare.com/counter (costs 2 credits, refunds 1).
- **Notes / contact:** Experimental demo deployment. Contact ask-research@cloudflare.com or `#mole-interop` on IETF Slack.
- **Last verified:** 2026-12

## Entry format

Add each Moderator as a level-three heading followed by a bullet list with these
fields:

- **Operator**: The organization or individual operating the Moderator.
- **Configuration URL**: Stable HTTPS URL for the Moderator configuration,
  including the `issuance-uri` and credential keys.
- **Draft version**: The draft or drafts the deployment implements.
- **Backing implementation**: The implementation named in
  [implementations.md](implementations.md), if public.
- **Endorsements accepted**: The Endorsement types and, where public, the
  Anchor Set size.
- **Credential types**: The Credential types and protocols the Moderator issues.
- **How to connect / deployment notes**: The protected resource or access model,
  any public test endpoint, and any other details useful to implementers.
- **Notes / contact**: Any remaining deployment details and a public contact.
- **Last verified**: The month the entry was last checked, in `YYYY-MM` form.

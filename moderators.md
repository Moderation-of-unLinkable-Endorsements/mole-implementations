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

### Shopify

- **Operator:** Shopify
- **Configuration URL:** TBD
- **Draft version:** TBD
- **Backing implementation:** TBD
- **Endorsements accepted:** TBD
- **Credential types:** TBD
- **How to connect / deployment notes:** Intended for Shopify merchant
  storefronts. Integration details TBD.
- **Notes / contact:** Shopify is committed to prototyping a MOLE Moderator
  for the upcoming pilot. The deployment is not yet available for
  interoperability testing.
- **Last verified:** 2026-12-18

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

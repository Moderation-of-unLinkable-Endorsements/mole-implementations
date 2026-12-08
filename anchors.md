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

_None listed yet._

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

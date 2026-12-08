# MOLE Implementations and Interoperability

This repository tracks public implementations of the Moderation of unLinkable
Endorsements (MOLE) architecture, together with publicly reachable Anchor and
Moderator deployments that can be used for implementation and interoperability
work.

It supports the MOLE IETF drafts in
[Moderation-of-unLinkable-Endorsements/internet-drafts](https://github.com/Moderation-of-unLinkable-Endorsements/internet-drafts)
and follows the approach used to track implementations for
[HPKE](https://github.com/cfrg/draft-irtf-cfrg-hpke) and
[MLS](https://github.com/mlswg/mls-implementations).

## Contents

- [Implementations](implementations.md): public Client, Anchor, Moderator, and
  library implementations.
- [Anchors](anchors.md): public Anchor deployments and how to obtain
  Endorsements from them.
- [Moderators](moderators.md): public Moderator deployments and how to connect
  to them.

## Communication

- Slack: [`#mole-interop`](https://ietf.slack.com/archives/C0CQMMH11CN) on
  [ietf.slack.com](https://ietf.slack.com). Use this channel for real-time
  implementation and interoperability discussion.
- Mailing list: [`mole@ietf.org`](https://mailarchive.ietf.org/arch/browse/mole/)
  ([subscribe](https://mailman3.ietf.org/mailman3/lists/mole.ietf.org/)). Use the
  list for protocol and architecture discussion.

## MOLE drafts

The MOLE drafts are maintained in the
[internet-drafts repository](https://github.com/Moderation-of-unLinkable-Endorsements/internet-drafts).
See that repository for the current draft list, editor's copies, and diffs.

## Adding an entry

Implementations and services are added or updated through pull requests. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the entry formats and the submission
process, and use the pull request template when opening a PR.

## Scope and disclaimer

Entries are informational. Listing an implementation or service does not imply
endorsement by the MOLE authors, the IETF, or the maintainers of this
repository, and does not make any statement about its security or fitness for a
particular purpose.

This repository records only information that is already public. Deployment
availability, configuration, and security are the responsibility of the
operator. Entries may be marked stale or removed if they can no longer be
verified, and operators may request that their service be updated or removed at
any time.

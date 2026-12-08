# Contributing

This repository relates to activities in the Internet Engineering Task Force
([IETF](https://www.ietf.org/)). All material in this repository is considered
Contributions to the IETF Standards Process, as defined in the intellectual
property policies of the IETF currently designated as
[BCP 78](https://www.rfc-editor.org/info/bcp78),
[BCP 79](https://www.rfc-editor.org/info/bcp79) and the
[IETF Trust Legal Provisions (TLP) Relating to IETF Documents](https://trustee.ietf.org/trust-legal-provisions.html).

Any edit, commit, pull request, issue, comment or other change made to this
repository constitutes Contributions to the IETF Standards Process
(https://www.ietf.org/).

You agree to comply with all applicable IETF policies and procedures, including
BCP 78, BCP 79, the TLP, and the TLP rules regarding code components (for
example, being subject to a Simplified BSD License) in Contributions.

## What this repository tracks

- Public implementations in [implementations.md](implementations.md).
- Public Anchor deployments in [anchors.md](anchors.md).
- Public Moderator deployments in [moderators.md](moderators.md).

Anyone may submit an entry for any public implementation or publicly reachable
deployment that is relevant to MOLE. Authorization from the operator is not
required to list a service, but the information you submit must be public and
accurate, and it must not include secrets, credentials, or personal data.

## Before you submit

- Use public, stable links, preferring HTTPS.
- Describe entries neutrally. Do not include marketing claims or rankings.
- Keep entries in alphabetical order by display name, and update an existing
  entry instead of adding a duplicate.
- State the draft version, or versions, that an implementation or deployment
  targets. Use the draft name and number, for example
  `draft-name-00`, or `-latest` when the implementation tracks the
  current editor's copy. The current draft list is in the
  [internet-drafts repository](https://github.com/Moderation-of-unLinkable-Endorsements/internet-drafts).
- Do not include secrets, credentials, user data, or non-public contact details.
- Submit only information that is already public or that you are authorized to
  publish.

## Entry formats

### Implementations

Add one row to the table in [implementations.md](implementations.md). The row
template is:

```markdown
| [Name](https://example.com/repo) | Rust | Client, Moderator | EC-IHAT, EC-ACT | draft-name-00 | Experimental | Source available under Apache-2.0. |
```

- **Implementation**: A link to the public source repository or documentation.
- **Language**: The primary implementation language or platform.
- **Roles**: `Client`, `Anchor`, `Moderator`, or `Library`.
- **Protocols**: `EC-IHAT`, `EC-ACT`, `VOLE-IHAT`, `VOLE-ACT`, `Longfellow`,
  `Privacy Pass`, or `HTTP transport`.
- **Draft version**: The draft or drafts implemented.
- **Status**: `Experimental`, `Interop`, or `Production`.
- **Notes**: Short, neutral details such as license or a link to interoperability
  results.

### Anchors

Add a level-three heading for the Anchor to [anchors.md](anchors.md), followed by
a bullet list in this form:

```markdown
### Example Anchor

- **Operator:** Example Org
- **Configuration URL:** https://anchor.example/mole/config
- **Draft version:** draft-name-00
- **Backing implementation:** [example-mole](https://example.com/repo)
- **Endorsement types:** EC-IHAT, issuance epoch `2026-10`
- **How to obtain endorsements:** Open grant endpoint; see https://anchor.example/mole
- **Notes / contact:** Test deployment with rate limits. Contact interop@example.com.
- **Last verified:** 2026-12
```

- **Configuration URL**: The stable public URL for the Anchor configuration,
  including the `grant-uri` where applicable.
- **Endorsement types**: The Endorsement types and epochs the Anchor issues.
- **How to obtain Endorsements**: The grant policy, such as open, account
  required, invite-only, or CAPTCHA-gated, with a link to operator documentation.
- **Notes / contact**: Any deployment details and a public contact.
- **Last verified**: The month you last checked the entry, in `YYYY-MM` form.

### Moderators

Add a level-three heading for the Moderator to
[moderators.md](moderators.md), followed by a bullet list in this form:

```markdown
### Example Moderator

- **Operator:** Example Org
- **Configuration URL:** https://moderator.example/mole/config
- **Draft version:** draft-name-00
- **Backing implementation:** [example-mole](https://example.com/repo)
- **Endorsements accepted:** EC-IHAT, Anchor Set size 4
- **Credential types:** EC-ACT
- **How to connect / deployment notes:** Public test resource at https://moderator.example/test.
- **Notes / contact:** Test deployment with rate limits. Contact interop@example.com.
- **Last verified:** 2026-12
```

- **Configuration URL**: The stable public URL for the Moderator configuration,
  including the `issuance-uri` and credential keys.
- **Endorsements accepted**: The Endorsement types and, where public, the
  Anchor Set size.
- **Credential types**: The Credential types and protocols the Moderator issues.
- **How to connect / deployment notes**: The protected resource or access model,
  any public test endpoint, and other details useful to implementers.
- **Last verified**: The month you last checked the entry, in `YYYY-MM` form.

The example URLs above are illustrative. Use the URL actually published by the
operator. Configuration discovery is still being defined in the MOLE drafts, so
these URLs may change as the drafts progress.

## Adding an implementation

1. Confirm that the implementation is public and implements at least one MOLE
   role or protocol.
2. Add a row to [implementations.md](implementations.md) using the format above.
3. Link to source code or public documentation, not to an unpublished product.

## Adding an Anchor or Moderator

1. Confirm that the deployment is publicly reachable and intended for public use
   or interoperability testing.
2. Confirm that the configuration URL is public and that you are not disclosing
   non-public information.
3. Add the entry to [anchors.md](anchors.md) or
   [moderators.md](moderators.md) using the format above.
4. Include a public contact for operational questions when one is available.

## Updating or removing an entry

- Submit a pull request that updates the existing entry and its `Last verified`
  date.
- Open an issue or pull request if you believe an entry is stale, inaccurate, or
  no longer public.
- Operators may request that their service be updated or removed at any time by
  opening an issue or pull request.
- Maintainers may mark an entry as stale or remove it when it can no longer be
  verified.

## Submission workflow

You can submit through the GitHub web interface or from a local clone.

From a local clone:

1. Fork the repository on GitHub.
2. Clone your fork and create a branch, for example
   `git checkout -b add-example-anchor`.
3. Edit the relevant file and preview the Markdown locally.
4. Commit your change with a short, descriptive message.
5. Push the branch to your fork.
6. Open a pull request against this repository and fill in the pull request
   template.

From the GitHub web interface:

1. Open the file you want to change.
2. Use the edit control to make the change.
3. Propose the change as a new branch and open a pull request.
4. Fill in the pull request template.

## Review criteria

Maintainers review entries for:

- Public relevance to MOLE.
- Public and stable links.
- Correct entry format and table or list ordering.
- No duplicates and no outdated information.
- No secrets, credentials, or personal data.
- Neutral, factual wording.

Maintainers may request changes, edit entries for formatting, or decline entries
that do not meet these criteria. A listing is informational and is not an
endorsement.

## Communication

- Real-time implementation and interoperability discussion:
  [`#mole-interop`](https://ietf.slack.com/archives/C0CQMMH11CN) on
  [ietf.slack.com](https://ietf.slack.com).
- Protocol and architecture discussion:
  [`mole@ietf.org`](https://mailarchive.ietf.org/arch/browse/mole/)
  ([subscribe](https://mailman3.ietf.org/mailman3/lists/mole.ietf.org/)).

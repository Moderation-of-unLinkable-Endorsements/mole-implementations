# Public MOLE implementations

This page lists public implementations of MOLE. An entry should point to source
code or public documentation and should implement at least one MOLE role or
protocol. Entries are kept in alphabetical order by implementation name.

To add or update an entry, follow [CONTRIBUTING.md](CONTRIBUTING.md).

| Implementation | Language | Roles | Protocols | Draft version | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| [guac](https://github.com/cloudflareresearch/guac) | Rust | Client, Anchor, Moderator, Library | VOLE-IHAT, VOLE-ACT, HTTP transport | draft-authors-mole-vole-ihat-latest, draft-authors-mole-vole-act-latest, draft-jms-mole-protocols-latest, draft-jms-mole-http-transport-latest | Experimental | Apache-2.0. Built on [vole-mole-rs](https://github.com/Moderation-of-unLinkable-Endorsements/vole-mole-rs); includes CLI and browser Wasm bindings. |
| [longfellow-zk](https://github.com/cloudflareresearch/longfellow-zk) | Rust | Library | Longfellow | draft-jms-mole-protocols-latest, draft-google-cfrg-libzk-latest | Experimental | Fork of `google/longfellow-zk` with MOLE mdoc endorsement circuits and local demo; Apache-2.0. |
| [mole-p256-rs](https://github.com/Moderation-of-unLinkable-Endorsements/mole-p256-rs) | Rust | Library | EC-IHAT, EC-ACT | draft-ladd-mole-ec-ihat-latest, draft-schlesinger-mole-ec-act-latest | Experimental | P-256 library with RustCrypto and BoringSSL backends; Apache-2.0. |
| [mole-plugin](https://github.com/aurel-fr/mole-plugin) | Rust | Client | EC-IHAT, EC-ACT, HTTP transport | draft-jms-mole-protocols-01, draft-jms-mole-http-transport-01 | Experimental | Stdio MCP server that gets endorsements from World IdP. Built on [mole-p256-rs](https://github.com/Moderation-of-unLinkable-Endorsements/mole-p256-rs). MIT OR Apache-2.0. |
| [vole-mole-rs](https://github.com/Moderation-of-unLinkable-Endorsements/vole-mole-rs) | Rust | Library | VOLE-IHAT, VOLE-ACT | draft-authors-mole-vole-ihat-latest, draft-authors-mole-vole-act-latest | Experimental | Post-quantum VOLE-in-the-Head library; Apache-2.0. |

## Column guide

- **Implementation**: Name of the implementation, linked to its public source
  repository or documentation.
- **Language**: Primary implementation language or platform.
- **Roles**: One or more of `Client`, `Anchor`, `Moderator`, or `Library`.
- **Protocols**: One or more of `EC-IHAT`, `EC-ACT`, `VOLE-IHAT`, `VOLE-ACT`,
  `Longfellow`, `Privacy Pass`, or `HTTP transport`.
- **Draft version**: The draft version implemented, for example
  `draft-name-00` or `-latest`.
- **Status**: One of `Experimental`, `Interop`, or `Production`.
- **Notes**: Short, neutral details such as license, maturity, or a link to
  interoperability results.

## Historical or out-of-date implementations

Implementations that target earlier drafts or are no longer maintained may be
moved here rather than removed. Include the draft or protocol generation they
target so that readers can judge their relevance.

# Changelog

Notable changes to `orbit-vector` are recorded here.

## Unreleased

### Fixed

- Reject nonprintable Unicode in record IDs and metadata keys/values.

### Documentation

- Replace the workspace-root install command with package-source guidance and clarify the provider
  adapter boundary.
- Clarify that provider adapters are separate from the vector capability package.
- Initial release notes for typed provider-neutral embeddings, records, matches, and the asynchronous
  vector store protocol.
- Documented bounded inputs and explicit score semantics. Embedding generation, provider clients,
  filtering, and index lifecycle remain outside the capability contract.

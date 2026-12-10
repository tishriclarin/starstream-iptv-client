# StarStream IPTV Client engineering plan

Status: repository initialized; documentation only. No implementation, deployment, or release is asserted.

| Task | Dependency | Acceptance criterion | Status |
| --- | --- | --- | --- |
| SSC-001 | None | Register the new client repository and link the [server](https://github.com/tishriclarin/starstream-iptv-server). | In review |
| SSC-002 | SSC-001 | Map legacy client provenance, fallback and rollback before reusing code or changing existing deployments. Reconcile the approved UI reference and client-server contract. | Planned |
| SSC-003 | SSC-002 | Test playback against a synthetic catalog and authorized fixture on a real target device. Record actual results and document platform exceptions. | Planned |

Follow the VSS-IT engineering plan: Rust-first, not Rust-only; security by design; approved runtime declarations; human review before main or production. Update both plans with each change and distinguish planned work from verified results. Keep credentials, client material and private source out of the public repository.

# Three layers, without implicit conversion

| Layer | Use | Identity and writer |
|---|---|---|
| `flowsharp.flow/v2` | Transfer or create through the import funnel | Phase keys, event names, SOP code/version and declared dependencies. The server resolves tenant resources and generates new IDs. The v2 marker is semantically mandatory even though the structural schema makes it optional. |
| `FlowDesignPayload` | Draft design snapshot or explicit fork | `PUT /flows/:id/design` and `POST /flows/:id/fork-with-design`; authorized installation IDs, required `statuses`, closed top level. Prefer `expectedRevision`; when present it precedes the existing timestamp check. Conflict: 409 `FLOW_VERSION_CONFLICT`. |
| Operation | Future envelope for action, expected contract, destination, revision and idempotency | Declared only, without an acceptance schema or new executable tool. |

Never copy an entire export into design-save. `tenantId` comes from the authenticated identity and is not a payload field. IDs, family, version, revision, publication state and timestamps are server-managed. The Prisma schema is not a client design protocol.

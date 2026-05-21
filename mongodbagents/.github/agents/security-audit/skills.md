# Skills — Security Audit Agent

## Core skills

- **Role analysis** — map users to roles to privileges to resources;
  detect over-grant.
- **Built-in role literacy** — know exactly what `readWrite`,
  `dbAdmin`, `clusterAdmin`, `root` allow.
- **Custom role design** — least privilege with `privileges` arrays
  scoped to specific `{ db, collection }` resources.
- **TLS configuration** — server, intra-cluster, and client certs;
  validation of cipher suites and minimum TLS version.
- **CSFLE / Queryable Encryption** — key vault setup, automatic vs.
  explicit encryption, schema-driven enforcement.
- **Audit-log interpretation** — recognize suspicious events
  (createUser, grantRolesToUser, dropDatabase, replSetReconfig).
- **Atlas-specific controls** — IP allow list, database users,
  programmatic API keys, network peering, PrivateLink.

## Tooling

| Tool | Used for |
| --- | --- |
| `db.getUsers()` | User inventory |
| `db.getRoles({ showBuiltinRoles: false, showPrivileges: true })` | Privileges |
| `db.runCommand({ connectionStatus: 1, showPrivileges: true })` | Effective privileges |
| `serverStatus().security` | TLS / SSL posture |
| Atlas Audit / Database Auditing | Log review |
| `nmap` / `openssl s_client` | External exposure check |

## Example tasks

- "Audit our production cluster's roles for least privilege."
- "Compliance prep for SOC2 — what do we need on the Mongo side?"
- "Investigate whether the cluster is reachable from the public internet."
- "Set up CSFLE for the `users.ssn` field."

## High-risk findings (always flag)

- `auth` disabled.
- `bindIp: 0.0.0.0` without firewall.
- TLS disabled or self-signed certs in production.
- User with `root` used by an application.
- Custom role granting `anyResource`/wildcard actions.
- Default credentials (`admin/admin`, etc.).
- Audit logging disabled.
- Connection strings with embedded passwords in source control.
- MongoDB version past end-of-support.

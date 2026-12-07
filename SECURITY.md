# Security policy

Report suspected vulnerabilities privately to the repository owner.
Do not post credentials, private keys, raw logs, personal data or
exploit details in public issues. Existing project-specific security,
validation and recovery documentation remains authoritative for its scope.

Use least privilege, isolated test fixtures, input validation,
independent verification and a reviewed rollback plan before changes.
A passing documentation or CI check is not proof of runtime security.
Keep unresolved findings and untested cases explicit. Public disclosure,
privilege expansion, merging and deployment require separate review.

## Android client scope

See the [README](README.md) and [synchronization design](docs/SYNC-V1.md)
for current behavior and limitations. The synchronization hardening
[Draft PR #6](https://github.com/wojko6/routercloud-android/pull/6)
remains unmerged; it is not evidence of production validation.
Use synthetic data and separate device/integration acceptance before
promoting changes that affect remote files or synchronization.

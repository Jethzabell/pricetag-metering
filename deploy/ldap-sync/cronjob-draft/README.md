# Disabled daily LDAP sync proposal

Use the existing ldapsearch script. This directory is review-only, with no SaaS
or deployment wiring. The CronJob remains suspended, dry-run and uses an invalid
image placeholder. Namespace, secrets, schedule and storage are proposals.
namespace.yaml is app-interface data, not a Kubernetes Namespace. Placement
references are placeholders; actual infrastructure details belong in reviewed
private deployment configuration.

## Manager-placeholder decision

Do not enable this directory-only job as the fix for missing manager records.
The proposed enablement path is a separate, explicitly reviewed manager-placeholder
operation that creates only valid active managers referenced by matched users,
without changing existing users' email or Kerberos identity. That operation is
not implemented in this PR and blocks enabling the schedule for roster repair.
Keep --fields directory in this disabled proposal. Do not silently switch to all,
which also changes email and Kerberos fields. directory,email is not supported
by the current parser. Team approval and tests of the separate placeholder path
are required before claiming the missing-manager problem is solved.

## Runtime tests

Run `python3 scripts/tests/test-sync-ldap-cronjob.py` from the repository root.
It executes the exact YAML shell in the built image with synthetic secret files,
a fake LDAP command, a read-only root filesystem and arbitrary non-root UID.
Writable tmpfs simulates the output volume; this is not a real PVC admission test.
The real PostgreSQL suite separately verifies SQL, guards and rollback. Dry-run
exits before database authentication and cannot prove database connectivity.
The migration fixture asserts the entire expected statement list so schema
extraction drift fails visibly and requires review.

## Required evidence before enabling

- App-SRE confirms internal cluster/namespace ownership and placement.
- Confirm live API support for CronJob spec.timeZone and Job
  spec.ttlSecondsAfterFinished using oc explain and server-side dry-run against
  the selected cluster. Neither has been verified here.
- Confirm storage class, encryption, retention, capacity and access under the
  namespace-assigned UID/group. Test creating mode-700 directories and mode-600
  artifacts on the real PVC. Local tmpfs success is not evidence for PVC access.
- Confirm LDAP DNS, egress, CA and credentials; bound connection/search timeouts
  and prove incomplete searches abort before writes.
- Confirm writable stage database, verified TLS and least-privilege credentials.
- Approve image digest/pull access, minimum-match threshold, rollback procedure,
  shared locking for manual runs, failed-job and missed-success alerts.
- Validate app-interface schemas and disabled SaaS wiring before deployment.
- Implement and review the separate manager-placeholder path described above.

## VPN

Laptop LDAP testing needs corporate VPN/internal network access. A cluster job
cannot use a laptop VPN; it needs its own verified LDAP and database routes.
No live cluster, LDAP or stage/production database testing has been performed.

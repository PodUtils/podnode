# Security

## Report a vulnerability

Do not open a public issue for a vulnerability. Use the private report of
GitHub: open <https://github.com/PodUtils/podnode/security/advisories/new>
and write these items:

* the component and its version (or the commit);
* the host environment and configuration that show the fault;
* the steps that reproduce the fault;
* what an attacker can do, and what the attacker must have first.

The maintainer replies in the report. A fix comes in a new version of
podnode, and the report becomes a public advisory after the release. The
maintainer notifies each sibling repository that depends on podnode.

## Supported versions

Only the latest release and `main` get fixes. This repository currently holds
only the skeleton design and work record (T-001).

## Dependencies and pins

* After M0 bootstrap (T-001), a workflow runs `cargo deny` on each push
  and each day for advisories, licenses, bans, and sources.
* An advisory stops CI. Update the crate, or replace it. If no fixed
  version exists and no code uses the affected part, record the advisory
  in the deny ignore list with the reason and the date it was read.

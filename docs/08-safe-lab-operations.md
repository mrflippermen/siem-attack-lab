# Safe laboratory operations / Operación segura del laboratorio

This project is an intentionally vulnerable educational environment. Treat its network, logs and credentials as disposable laboratory data.

## Before running

- Use an isolated virtual machine on a trusted host; do not expose services to the Internet or a shared corporate network.
- Review the Compose configuration for host port bindings, privileged containers, host mounts and network isolation before launching.
- Use synthetic records and unique disposable credentials. Never import customer logs, personal data or production secrets.
- Review installation commands before granting elevated permissions; take a VM snapshot first.

## Defensive learning outcomes

- Explain how log collection, parsing, indexing and alerting fit together.
- Document detection coverage, false positives and limitations with synthetic events.
- Measure time from event ingestion to analyst visibility in the isolated lab.
- Record the version of each dependency and the scope of each exercise.

## Shutdown and maintenance

Stop services after each exercise, remove disposable data when appropriate, and verify that published ports are no longer listening. Review dependency updates in a separate branch before applying them. Do not run attack simulations as unattended jobs or against external services.

## References

- [OWASP ASVS](https://owasp.org/projects/ASVS)
- [NIST CSF informative references](https://www.nist.gov/cyberframework/informative-references)

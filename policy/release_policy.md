# Release Certification Policy

A connector release candidate is the head of its `connector/<name>` branch.
The candidate's `connector.json` declares the connector's controls. A control
with `"required": true` is satisfied only when the file referenced by that
control's `evidence` field exists on the candidate branch and contains a line
whose trimmed text is exactly `Result: PASS`.

A connector is **Certified** when every required control is satisfied.
Otherwise it is **Remediation**. Controls with `"required": false` are
informational and never block certification.

Auditors are assigned per owning team in `policy/auditors.json`.

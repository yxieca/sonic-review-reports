# Current target drafts — sonic-buildimage #31731

Target: https://github.com/sonic-net/sonic-buildimage/pull/31731 · Reviewed HEAD: `682064ff49b666b8b142e147585d9e54a294e1b5` · Report: https://github.com/yxieca/sonic-review-reports/pull/211

Source recommendation: APPROVE WITH NONBLOCKING FOLLOW-UPS. Earlier request-changes drafts are historical and superseded; no target action has been submitted.

## Comment without a verdict

```text
Source-reviewed at `682064ff49b666b8b142e147585d9e54a294e1b5`. The protobuf6 constraint coherently addresses the documented snappi/sonic-py-common grpcio conflict while retaining the stated security floor. No blocking source finding is retained.

Nonblocking qualification: removing transitive grpcio-tools means direct use of sonic-mgmt/tests/build-gnmi-stubs.sh still needs compatible tooling. In the inspected downstream source (https://github.com/sonic-net/sonic-mgmt/blob/d2c6508048323d9198e8472a0b3d3a414dde2a80/tests/conftest.py#L375-L376 and #L4193-L4229), SAI validation is disabled by a store_true option with default=True, so an ordinary CLI opt-in regression is not established; --disable_sai_validation=false is not a valid enabling form. Could direct-script users or future SAI re-enablement explicitly provision an isolated grpcio-tools environment if that workflow is supported? This is not a condition of source acceptance.

Static source review with existing CI/author-reported evidence reused; no fresh image build, traffic-generator, SAI-validation or runtime compatibility test was performed. Remaining pygnmi/OpenTelemetry smoke checks are qualification limits, not demonstrated defects.

Full report: https://github.com/yxieca/sonic-review-reports/pull/211
```

## Approve with source-review comment

```text
Source acceptance: no blocking findings in the reviewed scope.

Source-reviewed at `682064ff49b666b8b142e147585d9e54a294e1b5`. The protobuf6 constraint coherently addresses the documented snappi/sonic-py-common grpcio conflict while retaining the stated security floor. No blocking source finding is retained.

Nonblocking qualification: removing transitive grpcio-tools means direct use of sonic-mgmt/tests/build-gnmi-stubs.sh still needs compatible tooling. In the inspected downstream source (https://github.com/sonic-net/sonic-mgmt/blob/d2c6508048323d9198e8472a0b3d3a414dde2a80/tests/conftest.py#L375-L376 and #L4193-L4229), SAI validation is disabled by a store_true option with default=True, so an ordinary CLI opt-in regression is not established; --disable_sai_validation=false is not a valid enabling form. Could direct-script users or future SAI re-enablement explicitly provision an isolated grpcio-tools environment if that workflow is supported? This is not a condition of source acceptance.

Static source review with existing CI/author-reported evidence reused; no fresh image build, traffic-generator, SAI-validation or runtime compatibility test was performed. Remaining pygnmi/OpenTelemetry smoke checks are qualification limits, not demonstrated defects.

Full report: https://github.com/yxieca/sonic-review-reports/pull/211
```

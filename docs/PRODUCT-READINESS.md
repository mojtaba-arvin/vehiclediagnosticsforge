# VehicleDiagnosticsForge product readiness

**Disposition: DEFER.** Repository creation is authorized by the portfolio-wide 133-repository authorization. This does not authorize vehicle-data processing, diagnostic claims, or deployment.

## Proposed scope

ECU/sensor/vehicle-system diagnostics for component degradation and abnormal behavior, with predictive failure/RUL only after sufficient verified data and prospective validation. This is a candidate concept, not implemented functionality.

## Required evidence before implementation

1. Named accountable owner and selected initial buyer/vehicle segment.
2. Supported makes/models, ECU/OBD/UDS protocol matrix, lawful access, and vehicle-data partner.
3. Read-only initial capability discovery, DTC lifecycle, freeze-frame provenance, and technician-confirmed repair lineage.
4. Clear non-overlap boundary against FleetSignalForge's fleet operations and route/fuel analytics.
5. Vehicle/driver/owner data rights, consent, privacy, security, retention/deletion, and insurer/OEM restrictions.
6. Component taxonomy, technician workflow, prediction horizon, RUL semantics, uncertainty, false alarms/missed failures, and safe escalation.
7. Vehicle-heldout labeled fault data, baselines, traceable labels, and prospective validation before predictive claims.
8. No actuator control or safety-critical vehicle control; maintenance decisions remain human-owned.
9. Reproducible protocol tests, malformed/stale-data handling, security review, independent pilot, and naming clearance.

## Candidate shared dependencies

The planning record identifies Data-to-Decision Copilot, iot-industrial-telemetry-platform, geospatial-digital-twin-engine, ai-evaluation-model-operations-toolkit, and industrial-condition-monitoring-analytics-pack. Verify ownership, contracts, permitted data, security, and operational status before integrating; no availability is assumed.

## Explicit non-claims

No diagnostic accuracy, predictive failure performance, RUL accuracy, safety advice, actuator control, or maintenance savings is implemented or verified.

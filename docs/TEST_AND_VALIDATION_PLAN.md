# Test and Validation Plan

Proceed in controlled stages using the selected platform manufacturer's documentation and applicable requirements. Do not begin with a live emergency-scene test.

## Stage 1 — Documentation and review
- [ ] Confirm airframe, flight controller, propulsion, battery, and payload models.
- [ ] Confirm payload mass and mounting compatibility.
- [ ] Review power distribution and electrical protection.
- [ ] Review communications and antenna installation.
- [ ] Confirm software versions and configuration backups.
- [ ] Complete a site-specific risk assessment.

## Stage 2 — Ground checks
- [ ] Inspect mechanical assembly.
- [ ] Verify sensor and payload mounting.
- [ ] Verify telemetry and ground-station connectivity.
- [ ] Verify image capture and file integrity.
- [ ] Verify timestamp handling, storage, and export.
- [ ] Confirm platform-specific disarm and emergency procedures.

## Stage 3 — Controlled flight evaluation

Only conduct flights with required permissions, trained personnel, and a suitable test area. Record test date/site, environmental conditions, platform configuration and software version, payload mass, operator roles, flight duration, communication quality, battery state at landing, and any failsafe activation, anomaly, or near miss.

## Stage 4 — Payload evaluation
- [ ] Image sharpness and field of view
- [ ] Performance under different lighting conditions
- [ ] Stability of image capture
- [ ] Timestamp and location association
- [ ] Data-transfer reliability
- [ ] Storage integrity

## Stage 5 — AI evaluation (if implemented)
Use representative, permissioned data. Document dataset provenance and rights, labeling method, data splits, precision, recall, false-positive and false-negative rates, environmental limitations, model version, compute hardware, and human-review procedure.

Do not use a single accuracy score as proof of operational rescue reliability.

## Stage 6 — Workflow evaluation
- [ ] Operator can identify platform status.
- [ ] Candidate observations can be reviewed and annotated.
- [ ] Observations have timestamps and traceable evidence references.
- [ ] AI suggestions are distinct from verified observations.
- [ ] Data can be exported to an authorized response team.
- [ ] Post-mission review and retention are documented.

Mark unperformed tests as `Not tested`, not `Pass`.

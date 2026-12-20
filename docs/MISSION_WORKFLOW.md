# Mission Workflow

This is a human-supervised workflow outline, not a flight manual.

## Before the mission
- Confirm that the operation is authorized and coordinate with the responsible incident lead.
- Define the approved search area and operating boundaries.
- Review environmental conditions and site hazards.
- Follow the selected platform manufacturer's pre-flight checklist.
- Inspect airframe, propulsion, battery, payload mounting, and communications.
- Confirm operator and observer responsibilities.
- Agree on abort, lost-link, low-battery, and emergency procedures.
- Confirm data-handling and privacy requirements.

## During the mission
- A qualified operator remains responsible for flight.
- Monitor platform status and communication quality.
- Capture observations only within the authorized task.
- Mark candidate points of interest for human review.
- Record observation time, permitted location reference, evidence reference, and operator notes.
- Stop or abort when conditions exceed approved limits.

## Observation review
Each candidate observation should include a unique ID, mission ID, timestamp/timezone, permitted location reference, evidence reference, description, AI output clearly marked as machine-generated, human reviewer, and verification status.

Suggested statuses: `unreviewed`, `under_review`, `verified_by_responder`, `not_confirmed`, `false_positive`, `closed`.

AI classification alone must never be treated as confirmation that a person is present or absent.

## After the mission
- Land and secure the platform.
- Review battery, payload, and airframe condition.
- Preserve logs and evidence in access-controlled storage.
- Share relevant observations only with authorized recipients.
- Record incidents, near misses, communication losses, and limitations.
- Follow data-retention and deletion policy.
- Conduct a post-mission debrief.

`mission_data/sample_mission_log.csv` illustrates a possible data format using synthetic entries only.

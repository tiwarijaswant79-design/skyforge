# AI and Computer Vision

AI-assisted image analysis is a possible module. No specific model, dataset, or detection capability is assumed by this starter repository.

## Intended role
A computer-vision component may help prioritize images or regions for human review. It must not make final rescue decisions or independently declare an area clear.

## Design requirements
- Define the task and intended operating conditions.
- Use datasets with documented provenance and appropriate permission.
- Avoid capability claims until separately validated.
- Record model version, thresholds, input resolution, and compute hardware.
- Evaluate false positives and false negatives.
- Test varied lighting, terrain, motion blur, occlusion, and camera angles.
- Preserve original evidence for review.
- Distinguish AI annotations from human-verified observations.

Depending on the task, evaluate precision, recall, false-positive rate, false-negative rate, processing latency, and environmental robustness. Do not present model confidence as a calibrated probability unless calibration has been evaluated.

A trained human reviewer must assess candidate detections. A model that does not flag an image must never be interpreted as proof that the search area is clear.

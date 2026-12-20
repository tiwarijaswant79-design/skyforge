# Software and Firmware

The actual software and flight-control configuration have not been supplied for this repository package.

Suggested organization:

```text
software/
├── onboard/
├── ground_station/
├── vision/
└── tools/
```

For each component, document purpose, language/framework version, hardware target, dependencies and licenses, build steps, configuration and secrets handling, test method/results, and known limitations.

Do not place flight-critical parameters or commands here without checking the selected autopilot documentation and completing a safety review. Never commit API keys, Wi-Fi credentials, private keys, tokens, or personal information.

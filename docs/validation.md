# Does each signal reach the right location?

Proposed bench protocol for V01 · No results are claimed.

1. Label the four physical sensors and photograph their positions on a test fixture. Record board revision, firmware, RC values, channel order, app build and session settings.
2. Record an unloaded baseline. Apply a known load to one sensor at a time with a fixed contact area. Release between trials. Repeat in randomized order.
3. Compare the selected multiplexer channel with the ADC log, BLE record, app gauge, socket marker and CSV column. Flag any mapping mismatch. Inspect inactive channels for cross-talk.
4. Repeat ascending and descending loads. Report response curves, hysteresis, within-load spread and drift during a hold. Repeat after remounting.
5. Compare device sample counts and timestamps with the export. Record gaps and reconnect behavior. Document any timing limits of the logs.

Before testing, agree on limits for repeatability, drift and missing samples. Require correct mapping for every channel. Report failures alongside successful runs. Keep ADC units until an independent calibration has been verified.

[Return to project](../README.md)

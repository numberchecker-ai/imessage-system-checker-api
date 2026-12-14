# iMessage System Checker API | NumberChecker

The [standard iMessage export](https://github.com/numberchecker-ai/imessage-checker-api) contains a phone number and activation status. The System export also describes device and software ranges and activation timing.

[Product overview](https://numberchecker.ai/products/imessage-system-checker) · [API reference](https://docs.numberchecker.ai/imessage-system-checker) · [Pricing](https://numberchecker.ai/pricing)

## Interpret the columns

- `system_version` and `device_model` can contain ranges or an unknown value. Keep these as text.
- `last_activated` records an activation event. It does not indicate when someone last sent a message.
- `last_activated_days` counts calendar days at delivery time. It does not update in a downloaded file.
- `device_count` records the number of registered devices.

The example shows the column order and an illustrative row. A second export made later can show a different day count.

## [Sample export](sample-result.csv)

```csv
number,activated,system_version,device_model,last_activated,last_activated_days,device_count
+12025550101,yes,iOS 18 and above,iPhone 11 and later,2026-11-25 22:50:18,6,2
```

These rows are fictional. Use authorized data only and keep result files private. Download the file within 60 days of task creation. An expired task returns HTTP 410 without a download link.

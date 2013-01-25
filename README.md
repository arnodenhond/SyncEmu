# SyncEmu

SyncEmu is a small Android app for testing how an I'm Watch app handles configuration updates from I'm Cloud. It turns a configuration definition into a form and sends the selected values to your app in an Android broadcast.

This project dates from 2013 and targets Android 1.6 (API level 4).

## Try the weather example

1. Run SyncEmu on the same device or emulator as the app you're testing.
2. Keep the sample JSON on the opening screen and tap **OK**. To test your own configuration, replace the sample with your I'm Cloud JSON first.
3. Enter `Italy` for `KEY_COUNTRY`, select Celsius for `KEY_DEGREES`, and tap **OK**.
4. Review the generated JSON. You can edit it here to test how your receiver handles different values. Tap **OK** again to send it.

The “Broadcast sent” message confirms that SyncEmu called `sendBroadcast()`. Check your receiving app to verify that it processed the update.

## Broadcast format

Listen for the action `it.imwatch.imcloud.UPDATE` and read the string extra `it.imwatch.JSON_DATA`. For the example above, the string contains this JSON.

```json
{
  "installed": true,
  "notificationActive": false,
  "configurationValues": {
    "KEY_COUNTRY": "Italy",
    "KEY_DEGREES": "1"
  }
}
```

The form supports two entry types under `configurationEntries`. A `string` entry supplies the text you enter. A `dropdown` entry supplies the zero-based position as a string, so the second option becomes `"1"`. SyncEmu sets `installed` to `true` and `notificationActive` to `false` when it generates the payload.

Use test data. The broadcast has no package restriction or receiver permission, so other apps on the device can receive it.

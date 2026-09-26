# Troubleshooting

## LED does not blink
Check `pinMode(LED_PIN, OUTPUT)` and confirm the board is powered.

## Blink timing is inconsistent
Use the shared `BLINK_INTERVAL_MS` parameter and verify both states use the same delay.

## Serial output is missing
Open Serial Monitor at 9600 baud and confirm `Serial.begin(9600)` is in `setup()`.

## Serial state is incorrect
Ensure the message is printed after the matching `digitalWrite()` state change.
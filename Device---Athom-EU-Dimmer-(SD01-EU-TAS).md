
[template](https://templates.blakadder.com/athom_SD01-EU-TAS.html)

Initial problem was that the MCU goes into a mode which no longer controls the light(s), although the MCU protocol appears to be working.

This is resolved by preventing 'off' being sent when the device is already 'off'.

The dimmer has MCU:

`00:00:01.740 TYA: MCU Product ID: {"p":"7rtuvgm0hzsonydz","v":"1.0.0","m":2}`


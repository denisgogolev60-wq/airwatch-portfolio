# Civilian alert demo

These are illustrative screens, not screenshots from a released build. The times and the example area are fictional.

| Example | Input | Expected display |
| --- | --- | --- |
| Active alert | Fresh status indicates an active alert | “Alert active”, when it was refreshed, and guidance to follow official instructions |
| Offline or stale | Status cannot be refreshed, or freshness is unknown | “Status unknown”, last confirmed update if available, and a prompt to check official channels |
| All clear | A fresh status explicitly reports no active alert | “No active alert reported”, with the last update time |

A failed request must never be shown as an all clear. The demonstration does not send notifications, request location access, or call any external service.

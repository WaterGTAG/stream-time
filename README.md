# Stream Time
**I recently made a stream time display for my own streams to make it seem more "TV ticker" style, and if you're a streamer looking for something similar, you can use this code too!**
If you want to support me, a star or a follow on social media (https://twitch.tv/watergtag 🤫) would be really appreciated!

P.S. If you want 24-hour time instead, remove the `% 12 || 12` on the Hours line. Have fun & God bless!

![Preview of stream time plugin in use on OBS, text reads: "11:39 PM SAT 57°F"](https://raw.githubusercontent.com/WaterGTAG/stream-time/refs/heads/main/preview.png)

## Old vs. New
|| old.html | new.html |
| ---         |     ---      |          --- |
|AM/PM support|✅|✅|
|Seconds support|❓ Requires modification|✅|
|Weather|❌|✅ via WeatherAPI.com API key|
|Day of the week|❌|✅|
|Comments in the code|❌|✅|
|12h/24h support|❓ Requires modification|❓ Requires modification|
|Works offline|❌ Uses time.is for time|❓ Time only, no weather|

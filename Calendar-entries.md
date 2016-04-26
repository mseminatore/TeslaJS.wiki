POST https://owner-api.teslamotors.com/api/1/vehicles/###########/command/upcoming_calendar_entries HTTP/1.1
Content-Type: application/json; charset=utf-8
Authorization: Bearer xxx
Content-Length: 444
Host: owner-api.teslamotors.com
Connection: Keep-Alive
User-Agent: Model S 1.1.72 (Nexus 5; Android REL 4.4.4; en_US)
Accept-Encoding: gzip,deflate

{"calendar_data":{"access_disabled":false,"calendars":[{"color":"ff9a9cff","events":[{"color":"ff9a9cff","location":"1 LaLa St, Fremont CA","start":1411941600000,"organizer":"zzzzz@gmail.com","name":"Testlled":false,"all_day":false,"tentative":false,"end":1411945200000}],"name":"zzzz@gmail.com"},{"color":"ff71aea7","eventszzzz@foo.com"}],"phone_name":"Nexus 5","uuid":"333239059961777"}}
```
This is for an event from 3-4pm on Sunday 9/28/2014, with a Red category color on the appointment.
in this same I had 2 accounts on the device with calendars but only 1 had events coming up. btw the colors don't seem to be used by the car right now, and not all fields are required (organizer at least isn't always available in a calendar item and its worked to send blank)

Note the times here are milliseconds since 1970 (vs seconds since 1970 for the scheduled timer time)
For the phone name, it appears just one of the name or id need to match, so what I did was have the user set up the phone name manually and send some random unique value as the uuid, which seems to work (neither value is exposed to apps on Windows Phone, well at least in the older APIs, uuid is available in WinPhone 8.1 apps but I still support 7.5 with my app)
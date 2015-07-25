### app
App contains the app name, which should be single words, up to 16 characters. 

### app_ver
This field is used to capture the version of the client software (i.e., the iOS app, Android app, PC client). Example values: 0.1, 1.2.0, 3.0.2a

### server_ver
For app functioning as a client-server pair, this field is used to capture the version of the server software. Example values: for example: 0.1, 1.2.0, 3.0.2a

### ingest_datetime
Timestamp field set by Data Cortex to track when the event was received and loaded in to the Data Cortex system.

### event_datetime
Timestamp field used to track when the event took place. 

When events are sent directly from the client, this value captures the client system time, which may have been altered by the user. In this case, event_datetime may be captured that are not consistent with other events (for example, in-app actions recorded before an install event) or with the ingest_datetime (for example, event recorded as taking place after the ingest_datetime).

### local_datetime
(View only) This field contains the same data as stored in event_datetime, translated into your organization's reporting timezone.

### device_type
This field is used used to capture the hardware type the user is on.
* desktop - used for all normal computers (laptop or desktop)

All other devices should be represented by values captured from the system:
* iPad5.3, iPhone3,1, Nexus 9, SAMSUNG-SM-G900A, LG-D950G

### device_family
This field is used to capture device information at a generalized level:
* iPad, iPhone, Android Tablet, Android Phone, etc.

No standard set of device_family values is specified. Rather, this field is dedicated to groupings determined by the app developer. The exact nature of the grouping is to be defined in the client logic and sent as part of the event bundle.

### os
This field is used to capture the operating system running on the client device. The following values provide complete coverage:
* windows
* ios
* android
* mac
* linux

### os_ver


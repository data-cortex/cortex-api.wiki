Welcome to the Data Cortex API version 1.

This API allows ingest of events into the Data Cortex analytics engine.

## API Endpoint
All calls are made on the standard data ingestion endpoint:

    https://api.data-cortex.com

## Request
Calls to the API are made with a POST to the API endpoint.

    POST /<org>/1/track?current_time=<time>

**\<org\>** - _string_ - Should be replaced with the organization short name.

**\<time\>** - _string_ - ISO 8601 date and time in UTC.  This is the time the request is sent.

The request should contain a JSON body. The client should be sure to set the the Content-Type header to "application/json".  The body is considered a "bundle".  Each bundle can contain multiple events.  The bundle has global properties and then a list of events.

The body should have the following structure:

    {
      /* global properties */
      "api_key": "xxxx",
      /* ... */
      "events": [ ... ]
    }

The events list must have at least one item in the list.  It may have up to 100 items in the list.

## Response
The API responds with the following depending on the result.

### Success
Events have been successfully processed.

     HTTP/1.1 200 OK
     Content-Type: text/plain
     Content-Length: 2
     Date: Sun, 10 Nov 2013 04:24:17 GMT

     OK

### Bad Request
Bad request.  Check with Data Cortex documentation and verify that you are sending all required fields and valid data types in those fields.

     HTTP/1.1 400 Bad Request

### Auth Failure
Bad API key.  Check with Data Cortex and verify your API key.  Productions clients should treat this as a fatal error and remove all events queued.

     HTTP/1.1 403 Forbidden

### All other error codes.
Internal server error. Clients should treat these as soft errors and resend the request.

     HTTP/1.1 500 Internal Server Error

## Example Requests

Example requests [here](REST-v1-Examples).

## Bundle Properties
The bundle has the following global properties.

**api_key** - _string_ - The api key specific to this application. Applications can have more than 1 API key, but can not be shared between applications.

**app_ver** - _string_ - The version of the application. 16 character maximum.

**server_ver** - _string_ - (optional) The version of the server. 16 character maximum.

**config_ver** - _string_ - (optional) The version of the configuration. 16 character maximum.

**user_tag** - _string_ - (optional) A unique ID for the user. Should only be inserted if the application is able to determine a unique stable user identity. User tags should be unique per user across the organization.  If they are not unique for a particular organization, they should be prefixed per application to make them unique. 62 character maximum. Also see [user anonymized data](REST-Documentation#user-anonymized-data).

For this and all other optional tags (facebook_tag, twitter_tag, etc.): If the value is not available, it must be omitted, otherwise all users associated with the placeholder value will be mapped to the same user_id.

**facebook_tag** - _string_ - (optional) The facebook ID of the user. 62 character maximum. Also see [user anonymized data](REST-Documentation#user-anonymized-data).

**twitter_tag** - _string_ - (optional) The twitter ID of the user. 62 character maximum. Also see [user anonymized data](REST-Documentation#user-anonymized-data).

**google_tag** - _string_ - (optional) The google ID of the user. 62 character maximum. Also see [user anonymized data](REST-Documentation#user-anonymized-data).

**game_center_tag** - _string_ - (optional) The iOS Game Center ID. Also see [user anonymized data](REST-Documentation#user-anonymized-data).

**device_tag** - _string_ - A unique ID for the device. IDFA for iOS, MAC Address for Android, a randomly generated value for the browser stored in a cookie or localStorage. 62 character maximum. Also see [user anonymized data](REST-Documentation#user-anonymized-data).

If no device_tag is available (for example, on Amazon Kindle devices), the the client should create unique tag to use as the device_tag. The generated device_tag should be stored for future use, so a stable device_tag can be sent with all requests originating from that device.

**device_type** - _string_ - type of device. 16 character max. e.g.

        desktop, iphone, iphone3g, iphone4, iphone5s, iphone5c, android

**os** - _string_ - The OS of the device. 16 character max. e.g.

        ios, mac, windows

**os_ver** - _string_ - The OS version. 16 character max.

**browser** - _string_ - (optional) The browser in use. 16 character max.

**browser_ver** - _string_ - (optional) The browser version. 16 character max.

**country** - _string_ - (optional) The uppercase 2 letter ISO 3166-1 alpha-2 country code of the device location.  Should not be included if the application can not determine the device location. If application does not pass in device location, location will be determined by geo-mapping the the geo_ip_address (if present) or the requestor IP address.

**geo_ip_address** - _string_ - (optional) The IP address to use to use for geo-mapping if country is not present.  Only used if country is not present.

**language** - _string_ - (optional) The lowercase 2 letter ISO 639-1 language code.  For browser applications it will be filled in with the value of "Accept-Language" if this property missing and the header is present.  This field must be sent if the "Accept-Language" header is not present in the request.

**group_tag** - _string_ - (optional) A tag used to group related events. Please see your product manager or your event definition spec for the contents of this tag. 32 character maximum.

**events** - _list of objects_ - A list of events. Each event is a dictionary containing several properties specific to that event.

## Event Taxonomy Properties
All calls (except experiment track) have these taxonomy properties.  Please see your product manager for definition of what to put in each field for the particular event.

**kingdom** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**phylum** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**class** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**order** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**family** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**genus** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**species** - _string_ - (optional) Taxonomy of the event. 32 character maximum.

**float1**  - _number_ - (optional) Value for the event.

**float2** - _number_ - (optional) Value for the event.

**float3** - _number_ - (optional) Value for the event.

**float4** - _number_ - (optional) Value for the event.

## Event Index
All event types (except for experiment track) support the event index property.
This property is useful for reconsiling data integrity from client to server.

**event_index**  - _number_ - (optional) Event index.  Must be an integer, can not be fractional.

## Installation Track
Includes all the taxonomy properties. In addition should have the following.

**type** - _string_ - "install"

**event_datetime** - _string_ - ISO 8601 date and time of the event in UTC. (e.g. 2013-11-07T10:42Z)

**online_status** - _string_ - (optional) Online status of the device when the event occurred.  The following values should be used:

        offline, online-wifi, online-cellular

## DAU Track
Includes all the taxonomy properties. In addition should have the following.

**type** - _string_ - "dau"

**event_datetime** - _string_ - ISO 8601 date and time of the event in UTC. (e.g. 2013-11-07T10:42Z)

**online_status** - _string_ - (optional) Online status of the device when the event occurred.  The following values should be used:

        offline, online-wifi, online-cellular

## Event Track
Includes all the taxonomy properties. In addition should have the following.

**type** - _string_ - "event"

**event_datetime** - _string_ - ISO 8601 date and time of the event in UTC. (e.g. 2013-11-07T10:42Z)

**online_status** - _string_ - (optional) Online status of the device when the event occurred.  The following values should be used:

        offline, online-wifi, online-cellular

## Economy Track
Includes all the taxonomy properties. In addition should have the following.

**type** - _string_ - "economy"

**event_datetime** - _string_ - ISO 8601 date and time of the event in UTC. (e.g. 2013-11-07T10:42Z)

**online_status** - _string_ - (optional) Online status of the device when the event occurred.  The following values should be used:

        offline, online-wifi, online-cellular

**spend_amount** - _number_ - Amount of spend.

**spend_currency** - _string_ - Currency of the spend event.  Real world currencies should use ISO 4217 currency codes, e.g. USD, EUR, GBP.  Real world values will be converted to USD for the analytics using the average daily exchange rate for that day.  Virtual currencies should make sure they do not overlap with ISO 4217 currency codes; the best way to do this is generally to make virtual currencies all lower case.  16 character maximum.

**spend_type** - _string_ - (optional) Type of spend.

## User Link Event
This event allows you to link different social networks to the device_tag of the user. In general, it is preferable to use the Global properties and send these values each time.  If that is infeasible for your application, then you can use this explicit event.

This event does not include all the taxonomy properties.  Only has the following:

**type** - _string_ - "link"

**event_datetime** - _string_ - ISO 8601 date and time of the event in UTC. (e.g. 2013-11-07T10:42Z)

**user_tag** - _string_ - (optional) A unique ID for the user. Should only be inserted if the application is able to determine a unique stable user identity. User tags should be unique per user across the organization.  If they are not unique for a particular organization, they should be prefixed per application to make them unique. 62 character maximum. Also see [user anonymized data](REST-Documentation#user-anonymized-data).

**facebook_tag** - _string_ - (optional) The facebook ID of the user. 62 character maximum. Also see [user anonymized data](REST-Documentation#user-anonymized-data).

**twitter_tag** - _string_ - (optional) The twitter ID of the user. 62 character maximum. Also see [user anonymized data](REST-Documentation#user-anonymized-data).

**google_tag** - _string_ - (optional) The google ID of the user. 62 character maximum. Also see [user anonymized data](REST-Documentation#user-anonymized-data).

**game_center_tag** - _string_ - (optional) The iOS Game Center ID. Also see [user anonymized data](REST-Documentation#user-anonymized-data).

## Message Send Track
Includes all the taxonomy properties. In addition should have the following. If the organization is using user anonymized data, the tags in this call should be anonymized in the same manner as other places in the api. See [user anonymized data](REST-Documentation#user-anonymized-data).

**type** - _string_ - "message_send"

**event_datetime** - _string_ - ISO 8601 date and time of the event in UTC. (e.g. 2013-11-07T10:42Z)

**network** - _string_ - Social network for the message send. For known networks the following should be used:

        facebook, twitter, google, email, sms

**channel** - _string_ - (optional) Type of send on the social network.

**from_tag** - _string_ - The social network id of the sender.

**to_list** - _list of strings_ - List of social network id's this message was sent to.  Each string has a 62 character maximum.

## Message Click Track
Includes all the taxonomy properties. In addition should have the following. If the organization is using user anonymized data, the tags in this call should be anonymized in the same manner as other places in the api. See [user anonymized data](REST-Documentation#user-anonymized-data).

**type** - _string_ - "message_click"

**event_datetime** - _string_ - ISO 8601 date and time of the event in UTC. (e.g. 2013-11-07T10:42Z)

**network** - _string_ - Social network for the message click. For known networks the following should be used:

        facebook, twitter, google, email, sms

**channel** - _string_ - (optional) Type of message on the social network.

**from_tag** - _string_ - Social network ID of the sender of the message that was clicked. 62 character maximum.

**to_tag** - _string_ - Social network ID of the recipient of the message that was clicked. 62 character maximum.

## Experiment Track
Does not include all the taxonomy properties.  Only has the following:

**type** - _string_ - "experiment"

**event_datetime** - _string_ - ISO 8601 date and time of the event in UTC. (e.g. 2013-11-07T10:42Z)

**experiment_name** - _string_ - Name of the experiment.  32 character maximum.

**variant_name** - _string_ - Name of the variant.  32 character maximum.  Send the empty string ("") to indicate the device has stopped being enrolled in the experiment.

# User Anonymized Data
The API takes several elements of user identifying data: user_tag, facebook_tag, game_center_tag, device_tag.  Depending on your particular data privacy policy you may choose to hash these data points before transmitting them to Data Cortex.

This data is used to correlate usage by users on multiple devices and platforms.  The output of the hash function should be stable across all application usage and across devices and applications for your organization. Therefor, if you choose to hash this data before transmitting it, the suggested procedure is to use global static key and use an HMAC (e.g. HMAC-SHA256) to hash the value before transmission.

# Error Handling
If the client encounters an error when sending to the backend service it should make sure to not resend the request immediately. At a minimum it should wait 30 seconds between attempts. Ideally the client should implement random exponential backoff.

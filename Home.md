Welcome to the Data Cortex API.

This API allows ingest of events into the Data Cortex analytics engine.

# Standard Call Arguments
All calls have these common parameters:

**app_name** - _string_ - The name of the application

**app_ver** - _string_ - The version of the application

**device_tag** - _string_ - A unique ID for the device.  IDFA for iOS, MAC Address for Android, a randomly generated value for Browser stored in a cookie or localStorage.  Should be the same across all usage on an individual device.

**device_type** - _string_ 

        desktop - For desktop browsers
        iphone - For iPhone
        ipod - For iPod
        ipad - For iPad
        android - For Android
        android_tablet - For Android Tablets

**os** - _string_ - The OS of the device

**os_ver** - _string_ - The OS version

**country** - _string_ - (optional) The 2 letter ISO 3166-1 alpha-2 country code of the device location.  Should not be included if the application can not determine the device location.

**language** - _string_ - The 2 letter ISO 639-1 language code 

**kingdom,phylum,class,order,family,genus,species** - _string_ - Taxonomy of the event


# Installation Track

Welcome to the Data Cortex Report API version 1.

This API allows accessing the reporting and meta-data of the Data Cortex system.

## API Endpoint
All calls are made on the standard data ingestion endpoint:

    https://report.data-cortex.com

## Login
Retrieve a session_key for future communication with the API.  Will generate an email to the specified address to authenticate the user.  The email will contain a verification URL that should be clicked to enable the session_key for access to the API.  You will need to record and enter the manual_code on that web page as well.

    POST /api/1/login

#### Request Arguments

**email** - _string_ - Email address of user to authenticate

#### Responses

    200 OK

##### Body 
Content-Type "application/json"

**result** - _string_ - "new_browser" - Indicates a new authentication

**session_key** - _string_ - Session key for this login.  Should be sent in a cookie or body of subsquent API calls.

**manual_code** - _string_ - Manual code for the verification process.

##### Cookies

**session_key** - _string_ - A secret key that should be stored and used in subsequent API calls.

## Logout
Disabled the current session.

	POST /api/1/logout

#### Request Arguments

None

#### Responses

    200 OK

Successfully disabled the session_key.

## User Information
Get information about the logged in user.

	GET /api/1/user

#### Request Arguments

None

#### Responses

    200 OK

**user_id** - _number_ - User ID

**email** - _string_ - User email address

**display_name** - _string_ - User display name

**org_list** - _list of objects_ - List of organizations this user belongs to

- **org_id** - _number_ - Organization ID

- **name** - _string_ - Organization name

<!-- -->
    403 Forbidden

Not logged in

## List Apps
List all application for this organization.

	GET /api/1/app

#### Request Arguments

**org_id** - _string_ - Organization ID

#### Responses

    200 OK

**app_list** - _list of objects_ - List of applications

- **app_id** - _number_ - Application ID

- **name** - _string_ - Application name

- **api_key_list** - _list of string_ - List of API keys for this application

<!-- -->
    403 Forbidden

Not allowed to list that organizations applications.

## Create App
Create application.

	GET /api/1/app

#### Request Arguments

**org_id** - _string_ - Organization ID

**app_name** - _string_ - Application Name

#### Responses

    200 OK

**app_id** - _number_ - Application ID

    403 Forbidden

Not allowed to add an application that organization.

## Delete App
Delete application

	DELETE /api/1/app/:app_id

#### Request Arguments

**app_id** - _string_ - Application ID

#### Responses

    200 OK

Application deleted.

    403 Forbidden

Not allowed to delete that application.


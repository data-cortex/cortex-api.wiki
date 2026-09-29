These endpoints all the management of applications and API keys used by the
data ingest endpoints.

## API Endpoint

All calls are made on the standard report endpoint:

    https://report.data-cortex.com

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

Create a new application.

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

Delete application. Beward, this will remove any API keys associated with
applications that are deleted. If clients are still in the wild sending events
with those API keys, future requests will be dropped.

    DELETE /api/1/app/:app_id

#### Request Arguments

**app_id** - _string_ - Application ID

#### Responses

    200 OK

Application deleted.

    403 Forbidden

Not allowed to delete that application.

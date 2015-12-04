

## Example Install Record

Request

```bash
curl -D - 'https://api.data-cortex.com/example/1/track?current_time=2015-12-04T17%3A52%3A47.373Z' -H 'Content-Type: application/json' --data '{"api_key":"dYlBxjMTYkXadqhnOyHnjo7iGb5bW1y0","app_ver":"0.1","device_tag":"omuADwHAV8S21ojwwOlLi20DdLCRjU8fOGJCtRUqqGbEKkijjl9lRKOGVUucid","os":"mac","os_ver":"10.11.1","browser":"chrome","browser_ver":"47.0.2526.73","language":"en","device_type":"desktop","events":[{"type":"install","kingdom":"organic","phylum":"organic","event_datetime":"2015-12-04T17:52:46.370Z"}]}'
```

Response

```
HTTP/1.1 200 OK
Access-Control-Allow-Headers: Content-Type
Access-Control-Allow-Methods: *
Access-Control-Allow-Origin: *
Access-Control-Max-Age: 3600
Cache-Control: no-cache, no-store, must-revalidate
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2015 17:55:37 GMT
ETag: W/"2-d736d92d"
Server: nginx/1.4.6 (Ubuntu)
Vary: X-HTTP-Method-Override
X-Powered-By: Express
Content-Length: 2
Connection: keep-alive

OK
```

## Example DAU Record

Request

```bash
curl -D - 'https://api.data-cortex.com/example/1/track?current_time=2015-12-04T17%3A52%3A47.373Z' -H 'Content-Type: application/json' --data '{"api_key":"dYlBxjMTYkXadqhnOyHnjo7iGb5bW1y0","app_ver":"0.1","device_tag":"omuADwHAV8S21ojwwOlLi20DdLCRjU8fOGJCtRUqqGbEKkijjl9lRKOGVUucid","os":"mac","os_ver":"10.11.1","browser":"chrome","browser_ver":"47.0.2526.73","language":"en","device_type":"desktop","events":[{"type":"dau","event_datetime":"2015-12-04T17:52:46.370Z"}]}'
```

Response

```
HTTP/1.1 200 OK
Access-Control-Allow-Headers: Content-Type
Access-Control-Allow-Methods: *
Access-Control-Allow-Origin: *
Access-Control-Max-Age: 3600
Cache-Control: no-cache, no-store, must-revalidate
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2015 17:55:37 GMT
ETag: W/"2-d736d92d"
Server: nginx/1.4.6 (Ubuntu)
Vary: X-HTTP-Method-Override
X-Powered-By: Express
Content-Length: 2
Connection: keep-alive

OK
```

## Example Event Record

Request

```bash
curl -D - 'https://api.data-cortex.com/example/1/track?current_time=2015-12-04T17%3A52%3A47.373Z' -H 'Content-Type: application/json' --data '{"api_key":"dYlBxjMTYkXadqhnOyHnjo7iGb5bW1y0","app_ver":"0.1","device_tag":"omuADwHAV8S21ojwwOlLi20DdLCRjU8fOGJCtRUqqGbEKkijjl9lRKOGVUucid","os":"mac","os_ver":"10.11.1","browser":"chrome","browser_ver":"47.0.2526.73","language":"en","device_type":"desktop","events":[{"type":"event","kingdom":"game_action","phylum":"game_start","class":"context","order":"1","species":"Example Level 1","event_datetime":"2015-12-04T17:52:46.370Z"}]}'
```

Response

```
HTTP/1.1 200 OK
Access-Control-Allow-Headers: Content-Type
Access-Control-Allow-Methods: *
Access-Control-Allow-Origin: *
Access-Control-Max-Age: 3600
Cache-Control: no-cache, no-store, must-revalidate
Content-Type: text/plain; charset=utf-8
Date: Fri, 04 Dec 2015 17:55:37 GMT
ETag: W/"2-d736d92d"
Server: nginx/1.4.6 (Ubuntu)
Vary: X-HTTP-Method-Override
X-Powered-By: Express
Content-Length: 2
Connection: keep-alive

OK
```

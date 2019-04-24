Applicable Releases: `release-0.2.0`, `release-0.3.0`, `release-0.3.1`

# Aim of the function

The `Ping` function is a quick way to verify that the API is up and functioning. When called, the system also does some basic back-end checks to ensure all is ok. Whenever you struggle to connect to the API, this should be your goto function to eliminate any obvious networking or back-end issues.

# Preparing to run the example

What may help is to set the environment variable `DEBUG` to 1: `$ export DEBUG=1`

# Example code

```
0001    $ python3
0002    Python 3.5.3 (default, Sep 27 2018, 17:25:39) 
0003    [GCC 6.3.0 20170516] on linux
0004    Type "help", "copyright", "credits" or "license" for more information.
0005    >>> from odc_pycommons.models import CommsRequest
0006    * debug enabled
0007    >>> from odc_pycommons.comms import get, get_service_uri
0008    >>> ping_request = CommsRequest(uri=get_service_uri(service_name='Ping'))
0009    >>> ping_response = get(request=ping_request)
0010    * debugging GET request
0011    * request={'trace_id': None, 'uri': 'https://data-us1.oculusd.com/v2/ping'}
0012    * Entering urlopen call
0013    send: b'GET /v2/ping HTTP/1.1\r\nAccept-Encoding: identity\r\nConnection: close\r\nHost: data-us1.oculusd.com\r\nUser-Agent: Python-urllib/3.5\r\n\r\n'
reply: 'HTTP/1.1 200 OK\r\n'
header: Content-Type header: Content-Length header: Connection header: Date header: Server header: Age header: X-Cache header: Via header: X-Amz-Cf-Id * Reading response
0014    * response_code=200
0015    * response={'is_error': False, 'warnings': [], 'response_code': 200, 'response_code_description': 'Ok', 'trace_id': None, 'response_data': '{\n  "Ping": "Ok"\n}\n'}
0016    >>> ping_response.to_dict()
{'ResponseDescription': 'Ok', 'ResponseCode': 200, 'Warnings': [], 'TraceId': None, 'IsError': False, 'Data': '{\n  "Ping": "Ok"\n}\n'}
0017    >>> 
```

# Step-by-step 

| Line #        | Discussion |
|:-------------:|------------|
| 0001          | The library only works with Python3 |
| 0005 and 0007 | Minimum imports required            |
| 0008          | Here we create a `CommsRequest` instance that contain the end-point URI, wihch was obtained by the `get_service_uri()` function. |
| 0009          | Execute the request and store the `CommsResponse` in the variable `ping_response` |
| 0016          | Inspecting the response. |
Applicable Releases: `release-0.2.0`, `release-0.3.0`, `release-0.3.1`

# Aim of this example

In many operations a bearer token is required to authorize the request. To obtain a bearer token, the user - in this case the `Root Account` - has to authenticate by supplying credentials.

Once the credentials are verified, the service will issue a temporary (in the case o root accounts) bearer token.

In this example we demonstrate the process of authentication and subsequent using of the bearer token in another call that requires it.

# Preparing to run the example

Ensure the library is installed.

Optionally you can set a `DEBUG` environment variable to `1` to get debug printout to `STDOUT`.

# Example Code

## Authentication Leg

Consider the following code:

```python
from odc_pycommons.comms import get_service_uri, get, json_post
from odc_pycommons.models import CommsRequest, CommsRestFulRequest
import json
uri = get_service_uri(service_name='AuthenticateRootAccount')
passphrase = '...your passphrase...'
root_account_id = '...your root account id...'
path_parameters = { '{rootAccountId}': root_account_id }
auth_request = CommsRestFulRequest(uri=uri, data={'Passphrase': passphrase})
auth_response = json_post(request=auth_request, path_parameters=path_parameters)
bearer_token = None
if auth_response.is_error is False:
    bearer_token = json.loads(auth_response.response_data)['Data']
```

**Note**: We set some variables in order to re-use them later on. You could clean-up this code a lot depending on your specific use-case.

The `bearer_token` should now contain your token. You can also, in REPL, do a `vars(auth_response)` to troubleshoot.

## Using the bearer token: Get a list of `Thing` groups

Sample code, assuming you are still in the same session/file as the previous example code snippet:

```python
uri = get_service_uri(service_name='RootAccountListThingGroups')
list_groups_request = CommsRequest(uri=uri)
list_groups_response = get(request=list_groups_request, path_parameters=path_parameters, bearer_token=bearer_token)
```

To view the actual groups, in REPL, you could do something like this:

```python
json.loads(list_groups_response.response_data)
{'Data': {'ThingGroups': [{'ThingGroupId': '...your thing group id...', 'ThingGroupName': 'Default Thing Group'}]}, 'ErrorMessage': None, 'IsError': False, 'Message': None, 'TraceId': 'xslo-QFcB-C5C9-DH9V'}
```
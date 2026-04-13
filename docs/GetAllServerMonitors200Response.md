# GetAllServerMonitors200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[ServerMonitor]**](ServerMonitor.md) |  | [optional] 
**meta** | [**MonitorsGet200ResponseMeta**](MonitorsGet200ResponseMeta.md) |  | [optional] 
**links** | [**MonitorsGet200ResponseLinks**](MonitorsGet200ResponseLinks.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_all_server_monitors200_response import GetAllServerMonitors200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetAllServerMonitors200Response from a JSON string
get_all_server_monitors200_response_instance = GetAllServerMonitors200Response.from_json(json)
# print the JSON string representation of the object
print(GetAllServerMonitors200Response.to_json())

# convert the object into a dict
get_all_server_monitors200_response_dict = get_all_server_monitors200_response_instance.to_dict()
# create an instance of GetAllServerMonitors200Response from a dict
get_all_server_monitors200_response_from_dict = GetAllServerMonitors200Response.from_dict(get_all_server_monitors200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



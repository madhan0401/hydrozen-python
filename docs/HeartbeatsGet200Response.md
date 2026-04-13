# HeartbeatsGet200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[HeartbeatMonitor]**](HeartbeatMonitor.md) |  | [optional] 
**meta** | [**MonitorsGet200ResponseMeta**](MonitorsGet200ResponseMeta.md) |  | [optional] 
**links** | [**MonitorsGet200ResponseLinks**](MonitorsGet200ResponseLinks.md) |  | [optional] 

## Example

```python
from openapi_client.models.heartbeats_get200_response import HeartbeatsGet200Response

# TODO update the JSON string below
json = "{}"
# create an instance of HeartbeatsGet200Response from a JSON string
heartbeats_get200_response_instance = HeartbeatsGet200Response.from_json(json)
# print the JSON string representation of the object
print(HeartbeatsGet200Response.to_json())

# convert the object into a dict
heartbeats_get200_response_dict = heartbeats_get200_response_instance.to_dict()
# create an instance of HeartbeatsGet200Response from a dict
heartbeats_get200_response_from_dict = HeartbeatsGet200Response.from_dict(heartbeats_get200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# MonitorsGet200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Monitor]**](Monitor.md) |  | [optional] 
**meta** | [**MonitorsGet200ResponseMeta**](MonitorsGet200ResponseMeta.md) |  | [optional] 
**links** | [**MonitorsGet200ResponseLinks**](MonitorsGet200ResponseLinks.md) |  | [optional] 

## Example

```python
from openapi_client.models.monitors_get200_response import MonitorsGet200Response

# TODO update the JSON string below
json = "{}"
# create an instance of MonitorsGet200Response from a JSON string
monitors_get200_response_instance = MonitorsGet200Response.from_json(json)
# print the JSON string representation of the object
print(MonitorsGet200Response.to_json())

# convert the object into a dict
monitors_get200_response_dict = monitors_get200_response_instance.to_dict()
# create an instance of MonitorsGet200Response from a dict
monitors_get200_response_from_dict = MonitorsGet200Response.from_dict(monitors_get200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



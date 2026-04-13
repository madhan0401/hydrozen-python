# MonitorsGet200ResponseLinks


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first** | **str** |  | [optional] 
**last** | **str** |  | [optional] 
**next** | **str** |  | [optional] 
**prev** | **str** |  | [optional] 
**var_self** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.monitors_get200_response_links import MonitorsGet200ResponseLinks

# TODO update the JSON string below
json = "{}"
# create an instance of MonitorsGet200ResponseLinks from a JSON string
monitors_get200_response_links_instance = MonitorsGet200ResponseLinks.from_json(json)
# print the JSON string representation of the object
print(MonitorsGet200ResponseLinks.to_json())

# convert the object into a dict
monitors_get200_response_links_dict = monitors_get200_response_links_instance.to_dict()
# create an instance of MonitorsGet200ResponseLinks from a dict
monitors_get200_response_links_from_dict = MonitorsGet200ResponseLinks.from_dict(monitors_get200_response_links_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



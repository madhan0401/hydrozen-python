# MonitorsGet200ResponseMeta


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **int** |  | [optional] 
**results_per_page** | **int** |  | [optional] 
**total** | **int** |  | [optional] 
**total_pages** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.monitors_get200_response_meta import MonitorsGet200ResponseMeta

# TODO update the JSON string below
json = "{}"
# create an instance of MonitorsGet200ResponseMeta from a JSON string
monitors_get200_response_meta_instance = MonitorsGet200ResponseMeta.from_json(json)
# print the JSON string representation of the object
print(MonitorsGet200ResponseMeta.to_json())

# convert the object into a dict
monitors_get200_response_meta_dict = monitors_get200_response_meta_instance.to_dict()
# create an instance of MonitorsGet200ResponseMeta from a dict
monitors_get200_response_meta_from_dict = MonitorsGet200ResponseMeta.from_dict(monitors_get200_response_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



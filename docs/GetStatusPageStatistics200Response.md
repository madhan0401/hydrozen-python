# GetStatusPageStatistics200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[StatusPageStatistic]**](StatusPageStatistic.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_status_page_statistics200_response import GetStatusPageStatistics200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetStatusPageStatistics200Response from a JSON string
get_status_page_statistics200_response_instance = GetStatusPageStatistics200Response.from_json(json)
# print the JSON string representation of the object
print(GetStatusPageStatistics200Response.to_json())

# convert the object into a dict
get_status_page_statistics200_response_dict = get_status_page_statistics200_response_instance.to_dict()
# create an instance of GetStatusPageStatistics200Response from a dict
get_status_page_statistics200_response_from_dict = GetStatusPageStatistics200Response.from_dict(get_status_page_statistics200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



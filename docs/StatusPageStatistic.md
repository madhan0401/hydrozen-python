# StatusPageStatistic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pageviews** | **int** |  | [optional] 
**visitors** | **int** |  | [optional] 
**formatted_date** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.status_page_statistic import StatusPageStatistic

# TODO update the JSON string below
json = "{}"
# create an instance of StatusPageStatistic from a JSON string
status_page_statistic_instance = StatusPageStatistic.from_json(json)
# print the JSON string representation of the object
print(StatusPageStatistic.to_json())

# convert the object into a dict
status_page_statistic_dict = status_page_statistic_instance.to_dict()
# create an instance of StatusPageStatistic from a dict
status_page_statistic_from_dict = StatusPageStatistic.from_dict(status_page_statistic_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



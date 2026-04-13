# GetAllStatusPages200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[StatusPage]**](StatusPage.md) |  | [optional] 
**meta** | [**MonitorsGet200ResponseMeta**](MonitorsGet200ResponseMeta.md) |  | [optional] 
**links** | [**MonitorsGet200ResponseLinks**](MonitorsGet200ResponseLinks.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_all_status_pages200_response import GetAllStatusPages200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetAllStatusPages200Response from a JSON string
get_all_status_pages200_response_instance = GetAllStatusPages200Response.from_json(json)
# print the JSON string representation of the object
print(GetAllStatusPages200Response.to_json())

# convert the object into a dict
get_all_status_pages200_response_dict = get_all_status_pages200_response_instance.to_dict()
# create an instance of GetAllStatusPages200Response from a dict
get_all_status_pages200_response_from_dict = GetAllStatusPages200Response.from_dict(get_all_status_pages200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



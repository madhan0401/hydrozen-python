# GetCustomDomain200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**CustomDomain**](CustomDomain.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_custom_domain200_response import GetCustomDomain200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetCustomDomain200Response from a JSON string
get_custom_domain200_response_instance = GetCustomDomain200Response.from_json(json)
# print the JSON string representation of the object
print(GetCustomDomain200Response.to_json())

# convert the object into a dict
get_custom_domain200_response_dict = get_custom_domain200_response_instance.to_dict()
# create an instance of GetCustomDomain200Response from a dict
get_custom_domain200_response_from_dict = GetCustomDomain200Response.from_dict(get_custom_domain200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



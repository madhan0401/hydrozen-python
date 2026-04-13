# DomainNamesGet200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[DomainMonitor]**](DomainMonitor.md) |  | [optional] 
**meta** | [**MonitorsGet200ResponseMeta**](MonitorsGet200ResponseMeta.md) |  | [optional] 
**links** | [**MonitorsGet200ResponseLinks**](MonitorsGet200ResponseLinks.md) |  | [optional] 

## Example

```python
from openapi_client.models.domain_names_get200_response import DomainNamesGet200Response

# TODO update the JSON string below
json = "{}"
# create an instance of DomainNamesGet200Response from a JSON string
domain_names_get200_response_instance = DomainNamesGet200Response.from_json(json)
# print the JSON string representation of the object
print(DomainNamesGet200Response.to_json())

# convert the object into a dict
domain_names_get200_response_dict = domain_names_get200_response_instance.to_dict()
# create an instance of DomainNamesGet200Response from a dict
domain_names_get200_response_from_dict = DomainNamesGet200Response.from_dict(domain_names_get200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



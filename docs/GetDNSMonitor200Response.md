# GetDNSMonitor200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**DNSMonitor**](DNSMonitor.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_dns_monitor200_response import GetDNSMonitor200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetDNSMonitor200Response from a JSON string
get_dns_monitor200_response_instance = GetDNSMonitor200Response.from_json(json)
# print the JSON string representation of the object
print(GetDNSMonitor200Response.to_json())

# convert the object into a dict
get_dns_monitor200_response_dict = get_dns_monitor200_response_instance.to_dict()
# create an instance of GetDNSMonitor200Response from a dict
get_dns_monitor200_response_from_dict = GetDNSMonitor200Response.from_dict(get_dns_monitor200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



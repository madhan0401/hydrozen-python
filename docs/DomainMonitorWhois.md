# DomainMonitorWhois


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_datetime** | **datetime** |  | [optional] 
**updated_datetime** | **datetime** |  | [optional] 
**end_datetime** | **datetime** |  | [optional] 
**registrar** | **str** |  | [optional] 
**nameservers** | **List[str]** |  | [optional] 

## Example

```python
from openapi_client.models.domain_monitor_whois import DomainMonitorWhois

# TODO update the JSON string below
json = "{}"
# create an instance of DomainMonitorWhois from a JSON string
domain_monitor_whois_instance = DomainMonitorWhois.from_json(json)
# print the JSON string representation of the object
print(DomainMonitorWhois.to_json())

# convert the object into a dict
domain_monitor_whois_dict = domain_monitor_whois_instance.to_dict()
# create an instance of DomainMonitorWhois from a dict
domain_monitor_whois_from_dict = DomainMonitorWhois.from_dict(domain_monitor_whois_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



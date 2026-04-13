# DomainMonitorSsl


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organization** | **str** |  | [optional] 
**common_name** | **str** |  | [optional] 
**start_datetime** | **datetime** |  | [optional] 
**end_datetime** | **datetime** |  | [optional] 

## Example

```python
from openapi_client.models.domain_monitor_ssl import DomainMonitorSsl

# TODO update the JSON string below
json = "{}"
# create an instance of DomainMonitorSsl from a JSON string
domain_monitor_ssl_instance = DomainMonitorSsl.from_json(json)
# print the JSON string representation of the object
print(DomainMonitorSsl.to_json())

# convert the object into a dict
domain_monitor_ssl_dict = domain_monitor_ssl_instance.to_dict()
# create an instance of DomainMonitorSsl from a dict
domain_monitor_ssl_from_dict = DomainMonitorSsl.from_dict(domain_monitor_ssl_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



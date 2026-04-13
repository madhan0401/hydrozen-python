# DomainMonitor


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**project_id** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**target** | **str** |  | [optional] 
**whois** | [**DomainMonitorWhois**](DomainMonitorWhois.md) |  | [optional] 
**whois_notifications** | **List[int]** |  | [optional] 
**ssl** | [**DomainMonitorSsl**](DomainMonitorSsl.md) |  | [optional] 
**ssl_notifications** | **List[int]** |  | [optional] 
**total_checks** | **int** |  | [optional] 
**last_check_datetime** | **datetime** |  | [optional] 
**next_check_datetime** | **datetime** |  | [optional] 
**is_enabled** | **bool** |  | [optional] 
**last_datetime** | **str** |  | [optional] 
**datetime** | **datetime** |  | [optional] 

## Example

```python
from openapi_client.models.domain_monitor import DomainMonitor

# TODO update the JSON string below
json = "{}"
# create an instance of DomainMonitor from a JSON string
domain_monitor_instance = DomainMonitor.from_json(json)
# print the JSON string representation of the object
print(DomainMonitor.to_json())

# convert the object into a dict
domain_monitor_dict = domain_monitor_instance.to_dict()
# create an instance of DomainMonitor from a dict
domain_monitor_from_dict = DomainMonitor.from_dict(domain_monitor_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



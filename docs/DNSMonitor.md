# DNSMonitor


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**project_id** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**target** | **str** |  | [optional] 
**dns** | [**DNSMonitorDns**](DNSMonitorDns.md) |  | [optional] 
**notifications** | **List[int]** |  | [optional] 
**settings** | [**DNSMonitorSettings**](DNSMonitorSettings.md) |  | [optional] 
**total_checks** | **int** |  | [optional] 
**total_changes** | **int** |  | [optional] 
**last_check_datetime** | **datetime** |  | [optional] 
**next_check_datetime** | **datetime** |  | [optional] 
**last_change_datetime** | **str** |  | [optional] 
**is_enabled** | **bool** |  | [optional] 
**datetime** | **datetime** |  | [optional] 
**last_datetime** | **datetime** |  | [optional] 

## Example

```python
from openapi_client.models.dns_monitor import DNSMonitor

# TODO update the JSON string below
json = "{}"
# create an instance of DNSMonitor from a JSON string
dns_monitor_instance = DNSMonitor.from_json(json)
# print the JSON string representation of the object
print(DNSMonitor.to_json())

# convert the object into a dict
dns_monitor_dict = dns_monitor_instance.to_dict()
# create an instance of DNSMonitor from a dict
dns_monitor_from_dict = DNSMonitor.from_dict(dns_monitor_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



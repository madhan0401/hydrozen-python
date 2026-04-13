# DNSMonitorDns


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**a** | [**List[DNSRecordA]**](DNSRecordA.md) |  | [optional] 
**cname** | **List[object]** |  | [optional] 
**hinfo** | **List[object]** |  | [optional] 
**caa** | **List[object]** |  | [optional] 
**mx** | **List[object]** |  | [optional] 

## Example

```python
from openapi_client.models.dns_monitor_dns import DNSMonitorDns

# TODO update the JSON string below
json = "{}"
# create an instance of DNSMonitorDns from a JSON string
dns_monitor_dns_instance = DNSMonitorDns.from_json(json)
# print the JSON string representation of the object
print(DNSMonitorDns.to_json())

# convert the object into a dict
dns_monitor_dns_dict = dns_monitor_dns_instance.to_dict()
# create an instance of DNSMonitorDns from a dict
dns_monitor_dns_from_dict = DNSMonitorDns.from_dict(dns_monitor_dns_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# DNSMonitorSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dns_check_interval_seconds** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.dns_monitor_settings import DNSMonitorSettings

# TODO update the JSON string below
json = "{}"
# create an instance of DNSMonitorSettings from a JSON string
dns_monitor_settings_instance = DNSMonitorSettings.from_json(json)
# print the JSON string representation of the object
print(DNSMonitorSettings.to_json())

# convert the object into a dict
dns_monitor_settings_dict = dns_monitor_settings_instance.to_dict()
# create an instance of DNSMonitorSettings from a dict
dns_monitor_settings_from_dict = DNSMonitorSettings.from_dict(dns_monitor_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# HeartbeatMonitorSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_interval** | **int** |  | [optional] 
**run_interval_type** | **str** |  | [optional] 
**run_interval_grace** | **int** |  | [optional] 
**run_interval_grace_type** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.heartbeat_monitor_settings import HeartbeatMonitorSettings

# TODO update the JSON string below
json = "{}"
# create an instance of HeartbeatMonitorSettings from a JSON string
heartbeat_monitor_settings_instance = HeartbeatMonitorSettings.from_json(json)
# print the JSON string representation of the object
print(HeartbeatMonitorSettings.to_json())

# convert the object into a dict
heartbeat_monitor_settings_dict = heartbeat_monitor_settings_instance.to_dict()
# create an instance of HeartbeatMonitorSettings from a dict
heartbeat_monitor_settings_from_dict = HeartbeatMonitorSettings.from_dict(heartbeat_monitor_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



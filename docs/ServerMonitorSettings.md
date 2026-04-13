# ServerMonitorSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**server_check_interval_seconds** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.server_monitor_settings import ServerMonitorSettings

# TODO update the JSON string below
json = "{}"
# create an instance of ServerMonitorSettings from a JSON string
server_monitor_settings_instance = ServerMonitorSettings.from_json(json)
# print the JSON string representation of the object
print(ServerMonitorSettings.to_json())

# convert the object into a dict
server_monitor_settings_dict = server_monitor_settings_instance.to_dict()
# create an instance of ServerMonitorSettings from a dict
server_monitor_settings_from_dict = ServerMonitorSettings.from_dict(server_monitor_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



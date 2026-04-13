# ServerMonitor


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**project_id** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**target** | **str** |  | [optional] 
**settings** | [**ServerMonitorSettings**](ServerMonitorSettings.md) |  | [optional] 
**cpu_usage** | **float** |  | [optional] 
**ram_usage** | **float** |  | [optional] 
**disk_usage** | **float** |  | [optional] 
**cpu_load_1** | **float** |  | [optional] 
**cpu_load_5** | **float** |  | [optional] 
**cpu_load_15** | **float** |  | [optional] 
**is_enabled** | **bool** |  | [optional] 
**total_logs** | **int** |  | [optional] 
**last_log_datetime** | **datetime** |  | [optional] 
**datetime** | **datetime** |  | [optional] 
**last_datetime** | **datetime** |  | [optional] 

## Example

```python
from openapi_client.models.server_monitor import ServerMonitor

# TODO update the JSON string below
json = "{}"
# create an instance of ServerMonitor from a JSON string
server_monitor_instance = ServerMonitor.from_json(json)
# print the JSON string representation of the object
print(ServerMonitor.to_json())

# convert the object into a dict
server_monitor_dict = server_monitor_instance.to_dict()
# create an instance of ServerMonitor from a dict
server_monitor_from_dict = ServerMonitor.from_dict(server_monitor_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



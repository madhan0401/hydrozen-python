# NotificationHandlerGet200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[NotificationHandler]**](NotificationHandler.md) |  | [optional] 
**meta** | [**MonitorsGet200ResponseMeta**](MonitorsGet200ResponseMeta.md) |  | [optional] 
**links** | [**MonitorsGet200ResponseLinks**](MonitorsGet200ResponseLinks.md) |  | [optional] 

## Example

```python
from openapi_client.models.notification_handler_get200_response import NotificationHandlerGet200Response

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationHandlerGet200Response from a JSON string
notification_handler_get200_response_instance = NotificationHandlerGet200Response.from_json(json)
# print the JSON string representation of the object
print(NotificationHandlerGet200Response.to_json())

# convert the object into a dict
notification_handler_get200_response_dict = notification_handler_get200_response_instance.to_dict()
# create an instance of NotificationHandlerGet200Response from a dict
notification_handler_get200_response_from_dict = NotificationHandlerGet200Response.from_dict(notification_handler_get200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



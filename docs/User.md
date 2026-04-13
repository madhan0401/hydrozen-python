# User


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**type** | **str** |  | [optional] 
**email** | **str** |  | [optional] 
**billing** | [**UserBilling**](UserBilling.md) |  | [optional] 
**is_enabled** | **bool** |  | [optional] 
**plan_id** | **str** |  | [optional] 
**plan_expiration_date** | **datetime** |  | [optional] 
**plan_settings** | **Dict[str, object]** |  | [optional] 
**plan_trial_done** | **bool** |  | [optional] 
**language** | **str** |  | [optional] 
**timezone** | **str** |  | [optional] 
**country** | **str** |  | [optional] 
**var_date** | **datetime** |  | [optional] 
**last_activity** | **datetime** |  | [optional] 
**total_logins** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.user import User

# TODO update the JSON string below
json = "{}"
# create an instance of User from a JSON string
user_instance = User.from_json(json)
# print the JSON string representation of the object
print(User.to_json())

# convert the object into a dict
user_dict = user_instance.to_dict()
# create an instance of User from a dict
user_from_dict = User.from_dict(user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



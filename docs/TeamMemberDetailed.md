# TeamMemberDetailed


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**team_id** | **int** |  | [optional] 
**user_email** | **str** |  | [optional] 
**access** | [**TeamMemberAccess**](TeamMemberAccess.md) |  | [optional] 
**status** | **int** |  | [optional] 
**datetime** | **datetime** |  | [optional] 
**last_datetime** | **datetime** |  | [optional] 

## Example

```python
from openapi_client.models.team_member_detailed import TeamMemberDetailed

# TODO update the JSON string below
json = "{}"
# create an instance of TeamMemberDetailed from a JSON string
team_member_detailed_instance = TeamMemberDetailed.from_json(json)
# print the JSON string representation of the object
print(TeamMemberDetailed.to_json())

# convert the object into a dict
team_member_detailed_dict = team_member_detailed_instance.to_dict()
# create an instance of TeamMemberDetailed from a dict
team_member_detailed_from_dict = TeamMemberDetailed.from_dict(team_member_detailed_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# TeamMemberAccess


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**read** | **bool** |  | [optional] 
**create** | **bool** |  | [optional] 
**update** | **bool** |  | [optional] 
**delete** | **bool** |  | [optional] 

## Example

```python
from openapi_client.models.team_member_access import TeamMemberAccess

# TODO update the JSON string below
json = "{}"
# create an instance of TeamMemberAccess from a JSON string
team_member_access_instance = TeamMemberAccess.from_json(json)
# print the JSON string representation of the object
print(TeamMemberAccess.to_json())

# convert the object into a dict
team_member_access_dict = team_member_access_instance.to_dict()
# create an instance of TeamMemberAccess from a dict
team_member_access_from_dict = TeamMemberAccess.from_dict(team_member_access_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# GetTeamMemberLegacy200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**TeamMember**](TeamMember.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_team_member_legacy200_response import GetTeamMemberLegacy200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTeamMemberLegacy200Response from a JSON string
get_team_member_legacy200_response_instance = GetTeamMemberLegacy200Response.from_json(json)
# print the JSON string representation of the object
print(GetTeamMemberLegacy200Response.to_json())

# convert the object into a dict
get_team_member_legacy200_response_dict = get_team_member_legacy200_response_instance.to_dict()
# create an instance of GetTeamMemberLegacy200Response from a dict
get_team_member_legacy200_response_from_dict = GetTeamMemberLegacy200Response.from_dict(get_team_member_legacy200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



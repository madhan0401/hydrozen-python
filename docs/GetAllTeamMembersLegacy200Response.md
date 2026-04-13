# GetAllTeamMembersLegacy200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[TeamMember]**](TeamMember.md) |  | [optional] 
**meta** | [**MonitorsGet200ResponseMeta**](MonitorsGet200ResponseMeta.md) |  | [optional] 
**links** | [**MonitorsGet200ResponseLinks**](MonitorsGet200ResponseLinks.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_all_team_members_legacy200_response import GetAllTeamMembersLegacy200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetAllTeamMembersLegacy200Response from a JSON string
get_all_team_members_legacy200_response_instance = GetAllTeamMembersLegacy200Response.from_json(json)
# print the JSON string representation of the object
print(GetAllTeamMembersLegacy200Response.to_json())

# convert the object into a dict
get_all_team_members_legacy200_response_dict = get_all_team_members_legacy200_response_instance.to_dict()
# create an instance of GetAllTeamMembersLegacy200Response from a dict
get_all_team_members_legacy200_response_from_dict = GetAllTeamMembersLegacy200Response.from_dict(get_all_team_members_legacy200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



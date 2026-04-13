# StatusPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**domain_id** | **int** |  | [optional] 
**monitors_ids** | **List[int]** |  | [optional] 
**project_id** | **int** |  | [optional] 
**url** | **str** |  | [optional] 
**full_url** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**socials** | [**StatusPageSocials**](StatusPageSocials.md) |  | [optional] 
**logo_url** | **str** |  | [optional] 
**favicon_url** | **str** |  | [optional] 
**password** | **bool** |  | [optional] 
**timezone** | **str** |  | [optional] 
**custom_js** | **str** |  | [optional] 
**custom_css** | **str** |  | [optional] 
**pageviews** | **int** |  | [optional] 
**is_se_visible** | **bool** |  | [optional] 
**is_removed_branding** | **bool** |  | [optional] 
**is_enabled** | **bool** |  | [optional] 
**datetime** | **datetime** |  | [optional] 

## Example

```python
from openapi_client.models.status_page import StatusPage

# TODO update the JSON string below
json = "{}"
# create an instance of StatusPage from a JSON string
status_page_instance = StatusPage.from_json(json)
# print the JSON string representation of the object
print(StatusPage.to_json())

# convert the object into a dict
status_page_dict = status_page_instance.to_dict()
# create an instance of StatusPage from a dict
status_page_from_dict = StatusPage.from_dict(status_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



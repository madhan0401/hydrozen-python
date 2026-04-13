# openapi_client.LegacyTeamMembersApi

All URIs are relative to *https://app.hydrozen.io/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_team_member_legacy**](LegacyTeamMembersApi.md#delete_team_member_legacy) | **DELETE** /teams-member/{team_member_id} | Delete team member
[**get_all_team_members_legacy**](LegacyTeamMembersApi.md#get_all_team_members_legacy) | **GET** /teams-member | Retrieve all team members
[**get_team_member_legacy**](LegacyTeamMembersApi.md#get_team_member_legacy) | **GET** /teams-member/{team_member_id} | Retrieve one team member
[**update_team_member_legacy**](LegacyTeamMembersApi.md#update_team_member_legacy) | **POST** /teams-member/{team_member_id} | Update team member


# **delete_team_member_legacy**
> delete_team_member_legacy(team_member_id)

Delete team member

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://app.hydrozen.io/api
# See configuration.py for a list of all supported configuration parameters.
configuration = openapi_client.Configuration(
    host = "https://app.hydrozen.io/api"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (API Key): bearerAuth
configuration = openapi_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = openapi_client.LegacyTeamMembersApi(api_client)
    team_member_id = 56 # int | 

    try:
        # Delete team member
        api_instance.delete_team_member_legacy(team_member_id)
    except Exception as e:
        print("Exception when calling LegacyTeamMembersApi->delete_team_member_legacy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **team_member_id** | **int**|  | 

### Return type

void (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Team member deleted successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_all_team_members_legacy**
> GetAllTeamMembersLegacy200Response get_all_team_members_legacy(page=page, results_per_page=results_per_page)

Retrieve all team members

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.get_all_team_members_legacy200_response import GetAllTeamMembersLegacy200Response
from openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://app.hydrozen.io/api
# See configuration.py for a list of all supported configuration parameters.
configuration = openapi_client.Configuration(
    host = "https://app.hydrozen.io/api"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (API Key): bearerAuth
configuration = openapi_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = openapi_client.LegacyTeamMembersApi(api_client)
    page = 1 # int |  (optional) (default to 1)
    results_per_page = 25 # int |  (optional) (default to 25)

    try:
        # Retrieve all team members
        api_response = api_instance.get_all_team_members_legacy(page=page, results_per_page=results_per_page)
        print("The response of LegacyTeamMembersApi->get_all_team_members_legacy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LegacyTeamMembersApi->get_all_team_members_legacy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] [default to 1]
 **results_per_page** | **int**|  | [optional] [default to 25]

### Return type

[**GetAllTeamMembersLegacy200Response**](GetAllTeamMembersLegacy200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of team members |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_team_member_legacy**
> GetTeamMemberLegacy200Response get_team_member_legacy(team_member_id)

Retrieve one team member

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.get_team_member_legacy200_response import GetTeamMemberLegacy200Response
from openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://app.hydrozen.io/api
# See configuration.py for a list of all supported configuration parameters.
configuration = openapi_client.Configuration(
    host = "https://app.hydrozen.io/api"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (API Key): bearerAuth
configuration = openapi_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = openapi_client.LegacyTeamMembersApi(api_client)
    team_member_id = 56 # int | 

    try:
        # Retrieve one team member
        api_response = api_instance.get_team_member_legacy(team_member_id)
        print("The response of LegacyTeamMembersApi->get_team_member_legacy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LegacyTeamMembersApi->get_team_member_legacy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **team_member_id** | **int**|  | 

### Return type

[**GetTeamMemberLegacy200Response**](GetTeamMemberLegacy200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Team member details |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_team_member_legacy**
> MonitorsPost201Response update_team_member_legacy(team_member_id, status=status)

Update team member

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.monitors_post201_response import MonitorsPost201Response
from openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://app.hydrozen.io/api
# See configuration.py for a list of all supported configuration parameters.
configuration = openapi_client.Configuration(
    host = "https://app.hydrozen.io/api"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (API Key): bearerAuth
configuration = openapi_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = openapi_client.LegacyTeamMembersApi(api_client)
    team_member_id = 56 # int | 
    status = True # bool | Enable or disable team member (optional)

    try:
        # Update team member
        api_response = api_instance.update_team_member_legacy(team_member_id, status=status)
        print("The response of LegacyTeamMembersApi->update_team_member_legacy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LegacyTeamMembersApi->update_team_member_legacy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **team_member_id** | **int**|  | 
 **status** | **bool**| Enable or disable team member | [optional] 

### Return type

[**MonitorsPost201Response**](MonitorsPost201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Team member updated |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


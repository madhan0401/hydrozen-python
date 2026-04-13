# openapi_client.UptimeMonitorsApi

All URIs are relative to *https://app.hydrozen.io/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**monitors_get**](UptimeMonitorsApi.md#monitors_get) | **GET** /monitors | Retrieve all uptime monitors
[**monitors_post**](UptimeMonitorsApi.md#monitors_post) | **POST** /monitors | Create uptime monitor


# **monitors_get**
> MonitorsGet200Response monitors_get(page=page, results_per_page=results_per_page)

Retrieve all uptime monitors

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.monitors_get200_response import MonitorsGet200Response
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
    api_instance = openapi_client.UptimeMonitorsApi(api_client)
    page = 56 # int |  (optional)
    results_per_page = 56 # int |  (optional)

    try:
        # Retrieve all uptime monitors
        api_response = api_instance.monitors_get(page=page, results_per_page=results_per_page)
        print("The response of UptimeMonitorsApi->monitors_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UptimeMonitorsApi->monitors_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] 
 **results_per_page** | **int**|  | [optional] 

### Return type

[**MonitorsGet200Response**](MonitorsGet200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of uptime monitors |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **monitors_post**
> MonitorsPost201Response monitors_post(name, target, port=port, type=type, project_id=project_id)

Create uptime monitor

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
    api_instance = openapi_client.UptimeMonitorsApi(api_client)
    name = 'name_example' # str | 
    target = 'target_example' # str | 
    port = 56 # int |  (optional)
    type = 'type_example' # str |  (optional)
    project_id = 56 # int |  (optional)

    try:
        # Create uptime monitor
        api_response = api_instance.monitors_post(name, target, port=port, type=type, project_id=project_id)
        print("The response of UptimeMonitorsApi->monitors_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UptimeMonitorsApi->monitors_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**|  | 
 **target** | **str**|  | 
 **port** | **int**|  | [optional] 
 **type** | **str**|  | [optional] 
 **project_id** | **int**|  | [optional] 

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
**201** | Monitor created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


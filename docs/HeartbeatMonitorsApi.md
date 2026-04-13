# openapi_client.HeartbeatMonitorsApi

All URIs are relative to *https://app.hydrozen.io/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**heartbeats_get**](HeartbeatMonitorsApi.md#heartbeats_get) | **GET** /heartbeats | Retrieve all heartbeat monitors
[**heartbeats_heartbeat_id_delete**](HeartbeatMonitorsApi.md#heartbeats_heartbeat_id_delete) | **DELETE** /heartbeats/{heartbeat_id} | Delete heartbeat monitor
[**heartbeats_heartbeat_id_get**](HeartbeatMonitorsApi.md#heartbeats_heartbeat_id_get) | **GET** /heartbeats/{heartbeat_id} | Retrieve one heartbeat monitor
[**heartbeats_heartbeat_id_post**](HeartbeatMonitorsApi.md#heartbeats_heartbeat_id_post) | **POST** /heartbeats/{heartbeat_id} | Update heartbeat monitor
[**heartbeats_post**](HeartbeatMonitorsApi.md#heartbeats_post) | **POST** /heartbeats | Create heartbeat monitor


# **heartbeats_get**
> HeartbeatsGet200Response heartbeats_get(page=page, results_per_page=results_per_page)

Retrieve all heartbeat monitors

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.heartbeats_get200_response import HeartbeatsGet200Response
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
    api_instance = openapi_client.HeartbeatMonitorsApi(api_client)
    page = 56 # int |  (optional)
    results_per_page = 56 # int |  (optional)

    try:
        # Retrieve all heartbeat monitors
        api_response = api_instance.heartbeats_get(page=page, results_per_page=results_per_page)
        print("The response of HeartbeatMonitorsApi->heartbeats_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HeartbeatMonitorsApi->heartbeats_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] 
 **results_per_page** | **int**|  | [optional] 

### Return type

[**HeartbeatsGet200Response**](HeartbeatsGet200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of heartbeat monitors |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeats_heartbeat_id_delete**
> heartbeats_heartbeat_id_delete(heartbeat_id)

Delete heartbeat monitor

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
    api_instance = openapi_client.HeartbeatMonitorsApi(api_client)
    heartbeat_id = 56 # int | 

    try:
        # Delete heartbeat monitor
        api_instance.heartbeats_heartbeat_id_delete(heartbeat_id)
    except Exception as e:
        print("Exception when calling HeartbeatMonitorsApi->heartbeats_heartbeat_id_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **heartbeat_id** | **int**|  | 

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
**204** | Heartbeat monitor deleted successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeats_heartbeat_id_get**
> HeartbeatsHeartbeatIdGet200Response heartbeats_heartbeat_id_get(heartbeat_id)

Retrieve one heartbeat monitor

### Example

* Bearer (API Key) Authentication (bearerAuth):

```python
import openapi_client
from openapi_client.models.heartbeats_heartbeat_id_get200_response import HeartbeatsHeartbeatIdGet200Response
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
    api_instance = openapi_client.HeartbeatMonitorsApi(api_client)
    heartbeat_id = 56 # int | 

    try:
        # Retrieve one heartbeat monitor
        api_response = api_instance.heartbeats_heartbeat_id_get(heartbeat_id)
        print("The response of HeartbeatMonitorsApi->heartbeats_heartbeat_id_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HeartbeatMonitorsApi->heartbeats_heartbeat_id_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **heartbeat_id** | **int**|  | 

### Return type

[**HeartbeatsHeartbeatIdGet200Response**](HeartbeatsHeartbeatIdGet200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Heartbeat monitor details |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeats_heartbeat_id_post**
> MonitorsPost201Response heartbeats_heartbeat_id_post(heartbeat_id, name=name, run_interval=run_interval, run_interval_type=run_interval_type, run_interval_grace=run_interval_grace, run_interval_grace_type=run_interval_grace_type, is_ok_notifications=is_ok_notifications, is_enabled=is_enabled)

Update heartbeat monitor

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
    api_instance = openapi_client.HeartbeatMonitorsApi(api_client)
    heartbeat_id = 56 # int | 
    name = 'name_example' # str |  (optional)
    run_interval = 56 # int |  (optional)
    run_interval_type = 'run_interval_type_example' # str |  (optional)
    run_interval_grace = 56 # int |  (optional)
    run_interval_grace_type = 'run_interval_grace_type_example' # str |  (optional)
    is_ok_notifications = [56] # List[int] |  (optional)
    is_enabled = True # bool |  (optional)

    try:
        # Update heartbeat monitor
        api_response = api_instance.heartbeats_heartbeat_id_post(heartbeat_id, name=name, run_interval=run_interval, run_interval_type=run_interval_type, run_interval_grace=run_interval_grace, run_interval_grace_type=run_interval_grace_type, is_ok_notifications=is_ok_notifications, is_enabled=is_enabled)
        print("The response of HeartbeatMonitorsApi->heartbeats_heartbeat_id_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HeartbeatMonitorsApi->heartbeats_heartbeat_id_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **heartbeat_id** | **int**|  | 
 **name** | **str**|  | [optional] 
 **run_interval** | **int**|  | [optional] 
 **run_interval_type** | **str**|  | [optional] 
 **run_interval_grace** | **int**|  | [optional] 
 **run_interval_grace_type** | **str**|  | [optional] 
 **is_ok_notifications** | [**List[int]**](int.md)|  | [optional] 
 **is_enabled** | **bool**|  | [optional] 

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
**200** | Heartbeat monitor updated |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeats_post**
> MonitorsPost201Response heartbeats_post(name, run_interval=run_interval, run_interval_type=run_interval_type, run_interval_grace=run_interval_grace, run_interval_grace_type=run_interval_grace_type, is_ok_notifications=is_ok_notifications, is_enabled=is_enabled)

Create heartbeat monitor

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
    api_instance = openapi_client.HeartbeatMonitorsApi(api_client)
    name = 'name_example' # str | 
    run_interval = 56 # int |  (optional)
    run_interval_type = 'run_interval_type_example' # str |  (optional)
    run_interval_grace = 56 # int |  (optional)
    run_interval_grace_type = 'run_interval_grace_type_example' # str |  (optional)
    is_ok_notifications = [56] # List[int] |  (optional)
    is_enabled = True # bool |  (optional)

    try:
        # Create heartbeat monitor
        api_response = api_instance.heartbeats_post(name, run_interval=run_interval, run_interval_type=run_interval_type, run_interval_grace=run_interval_grace, run_interval_grace_type=run_interval_grace_type, is_ok_notifications=is_ok_notifications, is_enabled=is_enabled)
        print("The response of HeartbeatMonitorsApi->heartbeats_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HeartbeatMonitorsApi->heartbeats_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**|  | 
 **run_interval** | **int**|  | [optional] 
 **run_interval_type** | **str**|  | [optional] 
 **run_interval_grace** | **int**|  | [optional] 
 **run_interval_grace_type** | **str**|  | [optional] 
 **is_ok_notifications** | [**List[int]**](int.md)|  | [optional] 
 **is_enabled** | **bool**|  | [optional] 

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
**200** | Heartbeat monitor created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

